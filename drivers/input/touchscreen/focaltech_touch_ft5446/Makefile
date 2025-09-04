#
# Makefile for the focaltech touchscreen drivers.
#

# Each configuration option enables a list of files.


PROJECT := $(subst full_,,$(TARGET_PRODUCT))
PROJECT := $(subst _dryonly,,$(TARGET_PRODUCT))
$(warning   -----------------------PROJECT_NAME:  $(PROJECT)-----------------------------)
ccflags-y += -I$(srctree)/drivers/input/touchscreen/focaltech_touch_ft5446/$(PROJECT)/
ccflags-y += -I$(srctree)/drivers/input/touchscreen/focaltech_touch_ft5446/$(PROJECT)/include/firmware/

ccflags-y += -I$(srctree)/drivers/misc/dev_features/dev_info/
NEW_MAKE_FILE := $(PWD)/vendor/tinno/$(TARGET_PRODUCT)/$(PROJECT_NAME)/kernel_config/Makefile
obj-$(CONFIG_TOUCHSCREEN_FTS_FT5446)	+=  focaltech_core.o
obj-$(CONFIG_TOUCHSCREEN_FTS_FT5446)	+=  focaltech_ex_fun.o
obj-$(CONFIG_TOUCHSCREEN_FTS_FT5446)	+=  focaltech_ex_mode.o
obj-$(CONFIG_TOUCHSCREEN_FTS_FT5446)	+=  focaltech_flash.o
obj-$(CONFIG_TOUCHSCREEN_FTS_FT5446)	+=  focaltech_gesture.o
obj-$(CONFIG_TOUCHSCREEN_FTS_FT5446)	+=  focaltech_esdcheck.o
obj-$(CONFIG_TOUCHSCREEN_FTS_FT5446)   +=  focaltech_i2c.o
obj-$(CONFIG_TOUCHSCREEN_FTS_FT5446)   +=  focaltech_point_report_check.o
obj-$(CONFIG_TOUCHSCREEN_FTS_FT5446)   +=  focaltech_flash/

