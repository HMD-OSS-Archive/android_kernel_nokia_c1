#
# Makefile for the focaltech touchscreen drivers.
#

# Each configuration option enables a list of files.
PROJECT := $(subst full_,,$(TARGET_PRODUCT))
$(warning   -----------------------PROJECT_NAME:  $(PROJECT)-----------------------------)
ccflags-y += -I$(srctree)/drivers/input/touchscreen/focaltech_ft6336u/$(PROJECT)/
ccflags-y += -I$(srctree)/drivers/input/touchscreen/focaltech_ft6336u/$(PROJECT)/include/firmware/

PROJECT_NAME := $(strip $(subst ro.project =,,$(shell cat $(PWD)/build.ini |grep ^ro.project)))
ifeq ($(strip $(PROJECT_NAME)),)
  $(warning --PROJECT_NAME -is null--please--do--lunch--$(TARGET_PRODUCT)-$(TARGET_BUILD_VARIANT)---)
endif

ccflags-y += -I$(srctree)/drivers/misc/dev_features/dev_info/

NEW_MAKE_FILE := $(PWD)/vendor/tinno/$(TARGET_PRODUCT)/$(PROJECT_NAME)/kernel_config/Makefile

ifneq ($(wildcard $(NEW_MAKE_FILE)),)
  include $(NEW_MAKE_FILE)
endif

ccflags-$(CONFIG_NO_ALSPS_TP_PS)	+= -DCONFIG_NO_ALSPS_TP_PS

obj-$(CONFIG_TOUCHSCREEN_FT6336U)	+=  focaltech_core.o
obj-$(CONFIG_TOUCHSCREEN_FT6336U)	+=  focaltech_ex_fun.o
obj-$(CONFIG_TOUCHSCREEN_FT6336U)	+=  focaltech_ex_mode.o
obj-$(CONFIG_TOUCHSCREEN_FT6336U)	+=  focaltech_flash.o
obj-$(CONFIG_TOUCHSCREEN_FT6336U)	+=  focaltech_gesture.o
obj-$(CONFIG_TOUCHSCREEN_FT6336U)	+=  focaltech_esdcheck.o
obj-$(CONFIG_TOUCHSCREEN_FT6336U)   +=  focaltech_i2c.o
obj-$(CONFIG_TOUCHSCREEN_FT6336U)   +=  focaltech_point_report_check.o
obj-$(CONFIG_TOUCHSCREEN_FT6336U)   +=  focaltech_flash/

