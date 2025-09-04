#
# Makefile for the focaltech touchscreen drivers.
#

# Each configuration option enables a list of files.



PROJECT := $(subst full_,,$(TARGET_PRODUCT))
$(warning   -----------------------PROJECT_NAME:  $(PROJECT)-----------------------------)
ccflags-y += -I$(srctree)/drivers/input/touchscreen/focaltech_touch_ft5446/$(PROJECT)/
ccflags-y += -I$(srctree)/drivers/input/touchscreen/focaltech_touch_ft5446/$(PROJECT)/include/firmware/
ccflags-y += -I$(srctree)/drivers/input/touchscreen/focaltech_touch_ft5446/

obj-$(CONFIG_TOUCHSCREEN_FTS_FT5446) += focaltech_upgrade_ft5446.o
