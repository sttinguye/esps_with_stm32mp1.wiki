# Set up

_Prepare Hardware and set up Workspace_

> [!NOTE]
> This document is lacking images

### Hardware checklist
You will need:
* STM32MP157x-DK2 board (e.g., STM32MP157C-DK2)
* MicroSD card with at least 8Gb of memory.
* Micro USB Type-B to USB Type-A cable.
* 5V/3A power supply.
* A Computer running Ubuntu 20.04 or 22.04.

The authors use the **STM32MP157C-DK2** board and a computer running **Ubuntu 22.04** so this document will refer to those devices. \
Change commands/codes accordingly if you use other platforms to replicate this work.

### Set up Workspace on the Ubuntu 22.04 machine

> [!TIP]
> open a text editor and copy these commands into it to see if you accidentally copy unnecessary characters, fix it, and finally copy into your terminal

Go to home directory \
```
cd
```
Create a workspace directory named `esps_ws` in home directory \
```
mkdir esps_ws esps_ws/toolchain esps_ws/bootloader esps_ws/tinysystem
```

***

# Build Cross-compiling toolchain
_Build crosstool-NG_

### Set up
Go to $HOME/esps_ws/toolchain directory \
```
cd $HOME/esps_ws/toolchain
```
Install necessary packages to build crosstool-NG tool
```
sudo apt install build-essential git autoconf bison flex texinfo help2man gawk libtool-bin libncurses5-dev unzip
```
Get crosstool-NG from its source repository, version 1.26.0
```
git clone https://github.com/crosstool-ng/crosstool-ng
cd crosstool-ng/
git checkout crosstool-ng-1.26.0
```

### Install crosstool-NG
https://crosstool-ng.github.io/docs/install/

Run this to generate configure script
```
./bootstrap
```
Install crosstool-NG locally in the current directory
```
./configure --enable-local
make
```
Test by running
```
./ct-ng help
```

### Configure crosstool-NG
https://crosstool-ng.github.io/docs/configuration/

Run this command to list available configuration files for multiple setups. crosstool-NG calls them _samples_.
```
./ct-ng list-samples
```
We wish to load a Cortex A7 sample because the STM32MP157C-DK2 has Cortex A7. However, as of April 2024, there is no Cortex A7 sample. So we will use the Cortex A5 sample and configure it further. \
One of the samples listed by the command above should display the `arm-cortexa5-linux-uclibcgnueabihf`. We will load this one. 
```
./ct-ng arm-cortexa5-linux-uclibcgnueabihf
```
Run this command to further configure our sample to suit our needs
```
./ct-ng menuconfig
```

The menuconfig will be displayed like the following image
![crosstool-NG menuconfig](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/6d5a3e83-6d01-4b87-ad64-4e0b32eecc8f)

In `Paths and misc options`
* enable `Try features marked as EXPERIMENTAL`

In `Target options`
* look for `Emit assembly for CPU`, press Enter and modify it to be `cortex-a7`
* look for `Use specific FPU`, press Enter and modify it to be `vfpv4`

In `Toolchain options`
* look for `Tuple's vendor string`, modify it to be `homemade`
* look for `Tuple's alias`, modify it to be `arm-linux`

In `Operating System`
* look for `Version of linux`, choose version `6.1.35`

_This image describe the above step_ 
![crosstool-NG version of linux](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/3a980cd8-8e1a-496c-8f84-41f019560279)

In `C-library`
* set `C library` to `musl`. Keep the default options.

In `C compiler`
* look for `Version of gcc`, modify it to be `12.3.0`
* look for `C++`, make sure it is enabled

In `Debug facilities`
* disable all

Save it, it will display to confirm if you want to save into `.config` file. Choose OK.

### Build crosstool-NG
https://crosstool-ng.github.io/docs/build/


Run this command to build
```
./ct-ng build
```

crosstool-NG toolchain will be installed into `$HOME/x-tools/`. You can change this in the menuconfig too. However, this document will refer to this path only.

### Test crosstool-NG


***

# Bootloader
https://wiki.stmicroelectronics.cn/stm32mpu/wiki/STM32MP157x-DKx_-_hardware_description

### Set up

Go to $HOME/esps_ws/bootloader directory
```
cd $HOME/esps_ws/bootloader
```

Plug the micro USB Type-B to USB Type-A cable to the board's USB port, named CN11 or ST-LINK.
Run this command. You should see `/dev/ttyACM0` appears
```
sudo dmesg
```
Run this command to install picocom, a program that communicates with the board through serial port.
```
sudo apt install picocom
```
Run this command to see who can read the serial console. You should see that only `root` and members of group `dialout` can read the serial console.
```
ls -l /dev/ttyACM0
```
Therefore, you need to run this command to add yourself to the group `dialout`
```
sudo adduser $USER dialout
```
You may have to reboot to have everything up to date.

Start the serial communication with this command
```
picocom -b 115200 /dev/ttyACM0
```
You can press a combination of `[Ctrl][a]` then `[Ctrl][x]` to exit the session.

### U-Boot Setup

Download U-Boot. Make sure your are in $HOME/esps_ws/bootloader directory.
```
git clone https://gitlab.denx.de/u-boot/u-boot
cd u-boot
git checkout v2023.04
```
Remember that we built our cross-compiling toolchain, the crosstool-NG, in directory $HOME/x-tools/
So for our case, the cross compilation tool binaries is in directory $HOME/x-tools/arm-homemade-linux-musleabihf/bin \
Therefore, before doing anything, we need to add the binaries to our $PATH to use the toolchain easily.
```
export PATH=$HOME/x-tools/arm-homemade-linux-musleabihf/bin:$PATH
```
Specify the cross-compiler prefix of the toolchain we built in the above section.
```
export CROSS_COMPILE=arm-linux-
```
Run this command to show the available configurations for the STM32MP15.
```
ls -l configs | grep stm32mp15
```
We will use the standard one: `stm32mp15_defconfig`. A `.config` file will be generated.
```
make stm32mp15_defconfig
```
Run this command to further configure our configuration file.
```
make menuconfig
```
The terminal should display a menu like the following image



```
```

```
```

```
```

```
```