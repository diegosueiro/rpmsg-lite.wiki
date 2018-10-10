# Welcome to the rpmsg-lite wiki!

This repository concentrate the required changes into the RPMsg-lite library to enable it to be used with the Zephyr RTOS.

## Supported Hardware

The supported hardware platform is the WaRP7 board which contains an NXP i.MX7 Solo SoC. This port has a dependency on another [custom Zephyr repository](github.com/diegosueiro/zephyr/tree/rpmsglite-imx) that adds the i.MX MU mailbox driver.

More details about how to generate the Linux distribution to run on the A7 core can be found [here](https://github.com/diegosueiro/meta-ipc/wiki/Yocto-Distribution-Build-and-Flash-Instructions).

## Build Instructions (WaRP7 specific)

1. Fetch the [custom Zephyr repository](github.com/diegosueiro/zephyr/tree/rpmsglite-imx) (rpmsglite-imx branch):
```
git clone -b rpmsglite-imx https://github.com/diegosueiro/zephyr.git
```
2. Fetch this repository (zephyr-support branch):
```
git clone -b zephyr-support https://github.com/diegosueiro/rpmsg-lite.git
```
3. Follow the [Zephyr Development Environment Setup on Linux](https://docs.zephyrproject.org/latest/getting_started/installation_linux.html) instructions:
4. Source Zephyr environment:
```
source <zephyr-src-root>/zephyr-env.sh
```
5. Go to RPMsg-lite remote echo sample directory:
```
cd <rpmsg-lite-src-root>/zephyr/samples/subsys/ipc/rpmsg_lite/remote_echo
```
6. Create and go to the build directory:
```
mkdir -p  build/warp7_m4 && cd build/warp7_m4
```
7. Use cmake to configure a Make-based build system:
```
cmake -DBOARD=warp7_m4 ../..
```
8. Run make on the generated to generate the Zephyr image:
```
make
```
Zephyr binary located at: ```zephyr/zephyr.bin```

## Flash Instructions
* Connect a micro USB cable in the J1 port between the host PC and WaRP7. This is the console serial port access (ttyUSB0)
* Connect a USB cable between the OTG WaRP7 port and the host PC
* On u-boot prompt populate the USB Mass Storage device:
```
=> ums 0 mmc 0
```
* Mount the first device (boot partition) on the Linux Host PC and copy the Zephyr binary under the `zephyr_rpmsg_tcm.bin` name:
```
cp zephyr/zephyr.bin <boot_partition_mount_point>/zephyr_rpmsg_tcm.bin
```
* Reset the board.

Using the [meta-ipc](https://github.com/diegosueiro/meta-ipc) Linux distribution, the Zephyr binary is loaded automatically when the u-boot executes the `bootcm` command.

Follow [these instructions](https://docs.zephyrproject.org/latest/boards/arm/warp7_m4/doc/warp7_m4.html#programming-and-debugging) to manually load the Zephyr image from u-boot prompt.