# rockchipdrm —— VOP2 硬件光标平面（RK3588 zeroT1）

## 为什么改

RK3588 的 VOP2 在主线/上游驱动里**没有 DRM cursor plane**（`grep -c cursor rockchip_drm_vop2.c`
= 0）。DRM 因此只能给 Xorg 提供**软件光标**：鼠标每移动一次就把「旧位置 + 新位置」标成脏区
（`drmModeDirtyFB`），合成器被迫重画整屏，与视频渲染争用同一个 vblank —— 表现为
**快速甩动鼠标时视频画面冻结 50ms~1.5s**（Chrome / mpv 窗口化播放都中招）。

本目录把上游 6.18.18 的 `drivers/gpu/drm/rockchip/` 整目录带过来（30 个 .c/.h），
在 3 个文件上打了「把一个 overlay 窗口注册成 cursor plane」的补丁：

| 文件 | 改动行数 | 内容 |
|---|---|---|
| `rockchip_drm_vop2.c` | +~210 | 读 DT `rockchip,cursor-wins`；按「第几个有 port 的 VP」分 cursor 窗口；cursor 窗口从 overlay 初始化中跳过、单独 `vop2_plane_init` 并传给 `drm_crtc_init_with_planes()`；`state->legacy_cursor_update = true`；cursor plane 编程后补 `setup_overlay()`；crtc enable 时从硬件回读 `old_layer_sel/old_port_sel`；设置 `mode_config.cursor_width/height = 64` |
| `rockchip_drm_vop2.h` | +6 | `struct vop2` 增加 `struct vop2_win *cursor_wins[ROCKCHIP_MAX_CRTC]` |
| `rockchip_vop2_reg.c` | +~20 | `rk3568_vop2_setup_layer_mixer()` 写完 `OVL_LAYER_SEL` 后，若 VP 已启用则**显式置 REG_DONE 的 `LAYERSEL_REGDONE_SEL`**（关键：层选择寄存器双缓冲，Xorg 把 cursor+mdoeset 放同一笔 commit 时 `atomic_begin` 提前返回，不锁存则光标永远不显示） |

## 和 DTS 的配合

`dts/mainline-6.18/rk3588-aiot3588a.dts`：

```dts
&vop {
    rockchip,cursor-wins = <8 9>;   /* Esmart2=phys_id 8、Esmart3=9，每个有 port 的 VP 一个 */
};
```

说明：**原厂 rockchipdrm.ko 不认识这个属性，会直接忽略**；只有本模块生效。

## 构建（目标内核 headers 交叉编译）

本项目**不随主机内核编译**，必须用 fnOS 目标内核的 headers：

1. 从 `work/kernel-fnos/6.18.18-rockchip.tar.gz` 解出 `header-rockchip-6.18.18-trim.tar.gz`
   到 `/tmp/rockchip-cursor-headers`；
2. **修掉 vendor headers 里的 x86 工具链残留**（否则交叉编译报错）：
   - 删 `-fconserve-stack`（Makefile 1072 行附近）、`-Wno-alloc-size-larger-than`、
     `-Wno-maybe-uninitialized`（`scripts/Makefile.extrawarn`）；
   - `include/config/auto.conf` 里 `CONFIG_CC_IMPLICIT_FALLTHROUGH=-Wimplicit-fallthrough=5` 改为空；
   - **重编 x86 版 fixdep**（`scripts/basic/`）和 **modpost**（`scripts/mod/`）：
     vendor 包里的这两个二进制是 aarch64 的，在 x86 主机上会被 qemu 拦截；
3. `make -C /tmp/rockchip-cursor-headers M=$PWD modules`（ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu-）；
4. `aarch64-linux-gnu-strip --strip-debug` 后放 `assets/modules/6.18.18-trim/rockchipdrm.ko`。

## initramfs 坑（与 tcpm / analogix_dp 同一个坑，必须处理）

`/boot/uInitrd-<ver>` 的 initramfs 里**打包了原厂 rockchipdrm.ko**（`MODULES=most`），
initramfs 阶段（~2.3s）会先于 rootfs 加载它；rootfs 里 `updates/zerot1/rockchipdrm.ko`
**永远不会生效**。所以：

- `scripts/prepare-boot.sh` 会用 `uinitrd-tool.py repack --replace` 把 uInitrd 里的
  `usr/lib/modules/<ver>/kernel/drivers/gpu/drm/rockchip/rockchipdrm.ko` 换成我们的版本；
- 板端手动替换时用 `mkinitramfs -o /boot/initrd.img-<ver> <ver>` + `mkimage` 重建，
  并同步 marker（见下）。

## marker（kernel-sync 校验）

`/boot/.zt1-uinitrd-<ver>.md5` 现在是**四位**：

```
<analogix_dp.ko md5> <uInitrd md5> <tcpm.ko md5> <rockchipdrm.ko md5>
```

前三位的旧格式（2 位/3 位）仍然向后兼容；改 ko 或重建 uInitrd 后必须重写 marker，
否则首次开机会走「修复模式」重编 initrd 并 30s 自动重启。

## 验证

```bash
# 1) 模块带补丁且被加载（build-id 与文件一致）
od -t x1 /sys/module/rockchipdrm/notes/.note.gnu.build-id

# 2) dmesg 应出现：
#    ZT1 vop2: cursor plane 64x64 (wins 0,1)
journalctl -k -b | grep "ZT1 vop2"

# 3) 层选择已真正锁存（不再是 0x76543210 恒等映射，正常形如 0x71543260）
busybox devmem 0xfdd90604 32

# 4) Xorg 用上硬件光标（动鼠标时 kprobe 应计数）
echo "p:drmc drm_mode_cursor_common" >> /sys/kernel/debug/tracing/kprobe_events
echo 1 > /sys/kernel/debug/tracing/events/kprobes/drmc/enable
# 屏幕上看光标是否恢复；xwd/import 截图永远看不到硬件光标，不要用截图判断
```

## 风险

- 显示驱动，替换后若黑屏可用串口/SSH 恢复（`/root/rockchipdrm.ko.bak-*`、`/root/uInitrd.bak-*`）；
- 本板 eDP 用 VP1、HDMI 用 VP2，cursor 窗口按「有 port 的 VP 顺序」分配；
- 与 vendor 闭源 GPU 无关：cursor plane 是 DRM 层，闭源 kbase + 软件渲染下同样生效。
