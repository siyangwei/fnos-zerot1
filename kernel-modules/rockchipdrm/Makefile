# SPDX-License-Identifier: GPL-2.0
#
# Out-of-tree build of the Rockchip DRM driver for the fnOS 6.18.18 kernel,
# carrying VOP2 hardware cursor plane support.
#
# On the target board:
#   make -C /lib/modules/$(uname -r)/build M=$PWD modules
# Cross build against the vendor headers:
#   make -C <vendor-headers> M=$PWD ARCH=arm64 \
#        CROSS_COMPILE=aarch64-linux-gnu- LLVM=1 modules

obj-m := rockchipdrm.o

rockchipdrm-y := rockchip_drm_drv.o rockchip_drm_fb.o rockchip_drm_gem.o
rockchipdrm-y += rockchip_drm_vop2.o rockchip_vop2_reg.o
rockchipdrm-y += rockchip_drm_vop.o rockchip_vop_reg.o
rockchipdrm-y += analogix_dp-rockchip.o
rockchipdrm-y += cdn-dp-core.o cdn-dp-reg.o
rockchipdrm-y += dw_hdmi-rockchip.o
rockchipdrm-y += dw_hdmi_qp-rockchip.o
rockchipdrm-y += dw-mipi-dsi-rockchip.o
rockchipdrm-y += inno_hdmi.o
rockchipdrm-y += rockchip_lvds.o
rockchipdrm-y += rockchip_rgb.o
rockchipdrm-y += rk3066_hdmi.o
