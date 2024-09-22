## What is Buildroot?

A Linux system is composed of a potentially large number of software components coming from different sources:

-   A bootloader, typically U-Boot, responsible for doing some minimal HW initialization, loading the Linux kernel and starting it
-   The Linux kernel itself, which implements features such as process management, memory management, scheduler, filesystems, networking stack and of course all device drivers for your hardware platform
-   User-space libraries and applications coming from the open-source community: command line tools, graphical libraries, networking libraries, cryptographic libraries, and more.
-   User-space libraries and applications developed internally, implementing the “business logic” of the embedded system

Buildroot is a set of Makefiles and script that automates the process of download the source code of the different software components, extract them, configure them, build them and install them. It ultimately generates a system image that is ready to be flashed, and which typically contains the bootloader, the Linux kernel image and the root filesystem. It is important to understand that Buildroot itself does not contain the source code for Linux, U-Boot or any other component: it is only a set of scripts/recipes that describes where to download the source code from, and how to build it.

![Principle of an embedded Linux build system](Building%20a%20Linux%20system%20for%20the%20STM32MP1%20basic%20system%20-%20Bootlin's%20blog/buildsystem-principle-1024x366.png)

## Building the minimal system with Buildroot

First, installing all the dependencies

```
sudo apt install g++ make libncurses-dev unzip bc bzip2 libelf-dev libssl-dev extlinux
```

Then start by getting the source of Buildroot from its upstream Git repository:

```
git clone -b st/2023.02.10 https://github.com/bootlin/buildroot.git
```

Starting a Buildroot configuration is then typically done by running `make menuconfig`, and then selecting all the relevant options for your system. Here, we are instead going to use a pre-defined configuration that offered for the STM32MP157-DK2 platform. There is a `BR2_EXTERNAL` repository for Buildroot, with a number of defconfigs that allow to quickly build embedded Linux systems for the STM32MP1 Discovery Kit platforms.

```
git clone -b st/2023.02.10 https://github.com/bootlin/buildroot-external-st.git
cd buildroot
```

Let’s continue by telling Buildroot to load the pre-defined configuration for the STM32MP157-DK2:

```
make BR2_EXTERNAL=../buildroot-external-st
st_stm32mp157f_dk2_demo_defconfig
```

We could start the build right away, as this configuration works fine, but to illustrate how to modify the configuration (and speed up the build!) we will adjust one aspect of the system configuration. To do so, let’s run Buildroot’s menuconfig.

```
make menuconfig
```

Once in _menuconfig_, go to the `Toolchain` sub-menu. By default the `Toolchain type` is `Buildroot toolchain`. Change it to `External toolchain` by pressing the _Enter_ key. When _Buildroot toolchain_ is selected, Buildroot builds its own cross-compiler, which takes quite some time. Selecting _External toolchain_ tells Buildroot to use a pre-existing cross-compiler, which in our case is the one provided by ARM for the ARMv7 architecture.

![](Building%20a%20Linux%20system%20for%20the%20STM32MP1%20basic%20system%20-%20Bootlin's%20blog/buildroot-toolchain-config-1024x157.png)

Exit _menuconfig_ and save the configuration. It is now time to start the build by running `make`

```
make
```

The build process took some time. All the build output is conveniently grouped in the sub-directory named `output/`, in which the most important results are in `output/images/`:

-   `output/images/zImage` is the Linux kernel image
-   `output/images/stm32mp157c-dk2.dtb` is the Device Tree Blob, i.e the piece of data that describes to the Linux kernel the hardware it is running on. We’ll talk more about Device Tree in the second blog post of this series
-   `output/images/rootfs.{ext4,ext2}` is the image of the root filesystem, i.e the filesystem that contains all the user-space libraries and applications. It’s using the _ext4_ filesystem format, which is the de-facto standard filesystem format in Linux for block storage.
-   `output/images/u-boot-spl.stm32` is the first stage bootloader
-   `output/images/u-boot.img` is the second stage bootloader
-   `output/images/sdcard.img` is a complete, ready-to-use SD card image, which was generated from the previous images

## Flashing and testing the system

First things first, we’ll need to write `sdcard.img` to a microSD card:

```
sudo dd if=output/images/sdcard.img of=/dev/mmcblk0 bs=1M conv=fdatasync status=progress
```

Of course, make sure that, on your system, the microSD card is really identified as `/dev/mmcblk0`. And beware that all the data on your microSD card will be lost!

Insert the microSD card in the microSD card connector of the STM32MP157-DK2 board, i.e connector `CN15`.

Connect a USB to micro-USB cable between your PC and the connector labeled `ST-LINK CN11` on the board. A device called `/dev/ttyACM0` will appear on your PC, through which you’ll be able to access the board’s serial port. Install and run a serial port communication program on your PC, your author’s favorite is the very minimalistic _picocom_:

```
picocom -b 115200 /dev/ttyACM0
```

Finally, power up the board by connecting a USB-C cable to connector `PWR_IN CN6`. You should then see a number of messages on the serial port, all the way up to `Buildroot login:`. You can then login with the `root` user, no password will be requested.

![STM32MP157-DK2 in situation](Building%20a%20Linux%20system%20for%20the%20STM32MP1%20basic%20system%20-%20Bootlin's%20blog/stm32mp157-dk2-829x1024.jpg)

## Understanding the Buildroot configuration

So far, we have used a pre-defined Buildroot configuration, without really understanding what it does and how it built this basic system for our board. So let’s go back in `make menuconfig` and see how Buildroot was configured.

In the `Target options` menu, obviously the _ARM Little Endian_ architecture was chosen, and more specifically _Cortex-A7_ was chosen as the _Target Architecture Variant_. Indeed the entire Linux system runs on the Cortex-A7 cores.

In the `Build options` menu, nothing was changed from the default values.

In the `Toolchain` menu, we previously modified to use an _External toolchain_ to use a pre-existing cross-compiler and save on build time. All other options were kept as their default.

In the `System configuration` menu, we defined the following things:

-   _Root filesystem overlay directories_ is set to `board/stmicroelectronics/stm32mp157-dk/overlay/`. This option tells Buildroot that the contents of the `board/stmicroelectronics/stm32mp157-dk/overlay/` directory must be copied into the root filesystem at the end of the build. It allows to add custom files to the root filesystem.
-   _Custom scripts to run after creating filesystem images_ is set to `support/scripts/genimage.sh` and the related option _Extra arguments passed to custom scripts_ is set to `-c board/stmicroelectronics/stm32mp157-dk/genimage.cfg`. This tells Buildroot to call this `genimage.sh` script at the very end of the build: its purpose is to generate the final SD card image we have used.

In the `Kernel` menu, we have obviously configured which Linux kernel version and configuration should be used:

-   We are downloading the Linux kernel source code as a tarball from Github, using a custom Buildroot macro called `github`. Based on this information, Buildroot will go to the Git repository at [https://github.com/STMicroelectronics/linux/](https://github.com/STMicroelectronics/linux/), and get the kernel version identified by the tag `v4.19-stm32mp-r1.2`
-   _Configuration file path_ is set to `board/stmicroelectronics/stm32mp157-dk/linux.config`. This is the file that contains the kernel configuration. We have prepared a custom kernel configuration to have a simple but working kernel configuration. Of course, it can be adjusted to your needs, as we will demonstrate in the next blog post.
-   We enabled the option _Build a Device Tree Blob (DTB)_ and set _In-tree Device Tree Source file names_ to `stm32mp157c-dk2`. This tells Buildroot to build and install the Device Tree Blob that matches our hardware platform.
-   Finally, we enabled _Install kernel image to /boot in target_, so that the kernel image and the Device Tree blob are installed inside the `/boot` directory in the root filesystem. Indeed, our U-Boot configuration will load them from here (see below).

In the `Target packages` menu, we have kept the default: only the _BusyBox_ package is enabled. [BusyBox](https://busybox.net/) is a very popular tool in the embedded Linux ecosystem: it provides a lightweight replacement for a Linux shell and most common Linux command line tools (cp, mv, ls, vi, wget, tar, and more). Our basic system in fact only contains BusyBox!

In the `Filesystem images` menu, we have enabled the _ext2/3/4 root filesystem_ type and chosen the _ext4_ variant. As explained above, _ext4_ is kind of the de-facto standard Linux filesystem for block storage devices such as SD cards.

In the `Bootloaders` menu, we enabled _U-Boot_, where a significant number of options need to be tweaked:

-   We download U-Boot from a STMicroelectronics Git repository at [https://github.com/STMicroelectronics/u-boot.git](https://github.com/STMicroelectronics/u-boot.git) and use the Git tag _v2018.11-stm32mp-r2.1_.
-   This U-Boot comes with a pre-defined configuration called `stm32mp15_basic`, which we select using _Board defconfig_.
-   However, it turns out that this pre-defined configuration enables the STM32 watchdog, and since our Linux user-space does not have a watchdog daemon to tick the watchdog regularly, it would reset constantly. Using a small additional snippet of U-Boot configuration, stored in the file `board/stmicroelectronics/stm32mp157-dk/uboot-fragment.config`, we disable the watchdog. Of course, it should be re-enabled and properly handled in Linux user-space for a final product.
-   In the _U-Boot binary format_ sub-menu, we tell Buildroot that the second stage bootloader image will be called `u-boot.img`, and this is the one Buildroot should install in `output/images`
-   We tell Buildroot that our U-Boot configuration will build a first stage bootloader called `spl/u-boot-spl.stm32`, which allows Buildroot to install it in `output/images`
-   Finally, we pass a custom `DEVICE_TREE=stm32mp157c-dk2` option in the U-Boot environment, which is needed for the U-Boot build process to find the Device Tree used internally by U-Boot.

Finally, in the `Host utilities` menu, we enable the `host genimage` package.

This entire configuration is saved in a simple text file called `configs/stm32mp157_dk_defconfig`, which is the one we loaded initially when running `make stm32mp157_dk_defconfig`. We suggest you take a moment to look at `configs/stm32mp157_dk_defconfig` and see the configuration options it defines.
