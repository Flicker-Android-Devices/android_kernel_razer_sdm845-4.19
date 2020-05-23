# SPDX-License-Identifier: GPL-2.0-only

# auto-detect subdirs
ifeq ($(CONFIG_ARCH_KONA), y)
include $(srctree)/techpack/camera/config/konacamera.conf
endif

ifeq ($(CONFIG_ARCH_LITO), y)
include $(srctree)/techpack/camera/config/litocamera.conf
endif

ifeq ($(CONFIG_ARCH_KONA), y)
LINUXINCLUDE    += \
		-include $(srctree)/techpack/camera/config/konacameraconf.h
endif

ifeq ($(CONFIG_ARCH_LITO), y)
LINUXINCLUDE    += \
		-include $(srctree)/techpack/camera/config/litocameraconf.h
endif

build-camera := $(CONFIG_SPECTRA_CAMERA_KONA)
ifeq ($(CONFIG_ARCH_SDM845), y)
ifneq ($(filter y,$(CONFIG_FIH) $(CONFIG_FIH_RC2)),)
include $(srctree)/techpack/camera/config/sdm845camera.conf
LINUXINCLUDE    += \
		-include $(srctree)/techpack/camera/config/sdm845cameraconf.h
build-camera := $(CONFIG_SPECTRA_CAMERA)
endif
endif

ifneq ($(build-camera),)
# Use USERINCLUDE when you must reference the UAPI directories only.
USERINCLUDE     += \
                -I$(srctree)/techpack/camera/include/uapi

# Use LINUXINCLUDE when you must reference the include/ directory.
# Needed to be compatible with the O= option
LINUXINCLUDE    += \
                -I$(srctree)/techpack/camera/include/uapi \
                -I$(srctree)/techpack/camera/include
obj-y += drivers/
endif
