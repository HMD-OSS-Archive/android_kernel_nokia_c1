#
# Makefile for the focaltech touchscreen drivers.
#

# Each configuration option enables a list of files.
PROJECT := $(subst full_,,$(TARGET_PRODUCT))
$(warning   -----------------------PROJECT_NAME:  $(PROJECT)-----------------------------)
ccflags-y += -I$(srctree)/drivers/input/touchscreen/focaltech_ft6336u/$(PROJECT)/
ccflags-y += -I$(srctree)/drivers/input/touchscreen/focaltech_ft6336u/$(PROJECT)/include/firmware/
ccflags-y += -I$(srctree)/drivers/input/touchscreen/focaltech_ft6336u/

obj-$(CONFIG_TOUCHSCREEN_FT6336U) += focaltech_upgrade_ft6336g.o
