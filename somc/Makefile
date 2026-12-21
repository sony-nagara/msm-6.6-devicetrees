ifeq ($(CONFIG_ARCH_WAIPIO), y)
DTC_INCLUDE += \
	$(srctree)/../sm8450-modules/qcom/opensource/audio-kernel/include \
	$(srctree)/../sm8450-modules/qcom/opensource/camera-kernel \
	$(srctree)/../sm8450-modules/qcom/opensource/synx-kernel
KBUILD_DTC_INCLUDE += $(DTC_INCLUDE)
endif

ifeq ($(CONFIG_BUILD_ARM64_DT_OVERLAY),y)
WAIPIO_BASE_DTB += ../qcom/waipio.dtb ../qcom/waipio-v2.dtb
WAIPIO_APQ_BASE_DTB += ../qcom/waipiop.dtb ../qcom/waipiop-v2.dtb

ifeq ($(CONFIG_MACH_SONY_PDX223),y)
SOMC_WAIPIO_BOARDS += \
	waipio-nagara-pdx223_generic-overlay.dtbo
endif

ifeq ($(CONFIG_MACH_SONY_PDX224),y)
SOMC_WAIPIO_BOARDS += \
	waipio-nagara-pdx224_generic-overlay.dtbo
endif

waipio-overlays-dtb-y += $(SOMC_WAIPIO_BOARDS) $(WAIPIO_BASE_DTB) $(WAIPIO_APQ_BASE_DTB)
waipio-dtb-y += $(SOMC_WAIPIO_BOARDS) $(WAIPIO_BASE_DTB) $(WAIPIO_APQ_BASE_DTB)
dtb-y += $(waipio-dtb-y)
endif

always-y	:= $(dtb-y)
subdir-y	:= $(dts-dirs)
clean-files	:= *.dtb *.dtbo
