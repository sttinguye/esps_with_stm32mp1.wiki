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
> Click on the "Copy" Icon of github to copy these commands, then open a text editor of your choice and paste the commands into it to modify the commands to suit your needs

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

The terminal should display a menu like the following image \
![U-Boot menuconfig](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/1ba8bc5a-8253-406d-bc20-516336fc649e)

Look for `Environment` submenu, enter it.
* look for option `Environment is not stored`, disable it.
* look for option `Environment is in a EXT4 filesystem`, enable it.
* Disable options for other storage: `Environment is in an MMC device`, `Environment is in SPI flash`, `Environment in a UBI volume`
* look for option `Name of the block device for the environment`, modify it to be `mmc`
* look for option `Device and partition for where to store the environment in EXT4`, modify it to be `0:4`
* look for option `Name of the EXT4 file to use for the environment`, modify it to be `/uboot.env`. In the author's case, it already has that name but your case may or may not the same.

The result should look like the following image \
![Environment submenu in U-Boot menuconfig](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/65969f02-ef86-4ce2-9e54-3d00c889b14f)

Exit the `Environment` submenu and enter the `Device Drivers` submenu.
* look for `Watchdog Timer Support` submenu, enter it. Look for `IWDG watchdog driver for STM32 MP's family`, disable it.

Exit the `Device Drivers` submenu, and enter the `Command line interface` submenu.
* look for `Info commands`, enable `config`

Save everything by locating to the `Save` option in the bottom of menuconfig.
![Save option in U-Boot menuconfig](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/1bb95b7f-3b73-42da-8bf6-59c44e30507f)

Exit the menuconfig. \

Run this command to install necessary packages to build U-Boot
```
sudo apt install libssl-dev device-tree-compiler swig python3-distutils python3-dev python3-setuptools
```

Run this command to build U-Boot.
> [!NOTE]
> This authors use the board STM32MP157C-DK2 so the string is `stm32mp157c-dk2`. If you use other boards, please make the change accordingly.

> [!TIP]
> If you computer has a Quad-Core CPU, you can add `-j8` in to your command to boost the building speed.
```
make DEVICE_TREE=stm32mp157c-dk2 -j8
```

### TF-A setup

Go to directory $HOME/esps_ws/bootloader and get TF-A from git
```
cd $HOME/esps_ws/bootloader
git clone https://git.trustedfirmware.org/TF-A/trusted-firmware-a.git
cd trusted-firmware-a/
git checkout v2.9
```
Add the cross-compilation binaries to our $PATH to use the cross-compiling toolchain easily.
```
export PATH=$HOME/x-tools/arm-homemade-linux-musleabihf/bin:$PATH
```
Build TF-A with these parameters.
> [!NOTE]
> This authors use the board STM32MP157C-DK2 so the string is `stm32mp157c-dk2`. If you use other boards, please make the change accordingly.
```
make CROSS_COMPILE=arm-linux- ARM_ARCH_MAJOR=7 ARCH=aarch32 PLAT=stm32mp1 \
AARCH32_SP=sp_min DTB_FILE_NAME=stm32mp157c-dk2.dtb BL33=../u-boot/u-boot-nodtb.bin \
BL33_CFG=../u-boot/u-boot.dtb STM32MP_SDMMC=1 fip all
```

Build results in `build/stm32mp1/release`. The important files are:
* The first stage bootloader, which is TF-A (TF-A BL2): `tf-a-stm32mp157c-dk2.stm32`
* The second stage bootloader, which is the FIP image, which includes U-Boot: `fip.bin`

Run this command to see the FIP image contents
```
./tools/fiptool/fiptool info build/stm32mp1/release/fip.bin
```

### Flash the bootloader

Plug in the microSD card into your computer.
Run this command to show the connected drives to your computer
```
lsblk -o NAME,FSTYPE,SIZE,MOUNTPOINT,LABEL 
```
If your computer has a microSD card port/slot, it should display something like `mmcblk0`. If you don't have a microSD card port/slot, you can put a microSD card into a USB card reader and plug it into your USB port, it will display `sdb`.

In Linux terms, the `sdb` is called device `/dev/sdb` and `mmcblk0` is called device `/dev/mmcblk0`.
The authors used a USB card reader, so the device on the authors' machine is `/dev/sdb`.
From now, this document will refer to device `/dev/sdb`, if you have `/dev/mmcblk0`, then make the change accordingly.

Before doing anything, we need to check if there is any partition of the microSD card is mounted on the machine
```
mount
```
If the result of the command above display any partitions from the microSD card. For example `/dev/sdb6`.
We run this command to un-mount all partitions.
```
sudo umount /dev/sdb*
```

> [!NOTE]
> If your device is `/dev/mmcblk0`, you can run `sudo umount /dev/mmcblk0p*`

Next, we erase the existing partition table, and partitions content by wiping the first 128MB of the microSD card.
```
sudo dd if=/dev/zero of=/dev/sdb bs=1M count=128
```

> [!NOTE]
> If your device is `/dev/mmcblk0`, you can run `sudo dd if=/dev/zero of=/dev/mmcblk0 bs=1M count=128`

Run this command to create the partitions on our microSD card
```
sudo parted /dev/sdb
```

> [!NOTE]
> If your device is `/dev/mmcblk0`, you can run `sudo parted /dev/mmcblk0`

After entering the above command, the terminal will display like the following. (Please don't copy these into terminal, it already shows it)
```
GNU Parted 3.4
Using /dev/sdb
Welcome to GNU Parted! Type 'help' to view a list of commands.
(parted) 
```
Next we create a GPT partition table. Please don't copy the "(parted) " string into the terminal, we put it here for readability and demonstrate that we are using the `parted` program, not the terminal.
```
(parted) mklabel gpt
```
Create the 4 partitions.
```
(parted) mkpart fsbl1 0% 4095s
(parted) mkpart fsbl2 4096s 6143s
(parted) mkpart fip 6144s 10239s
(parted) mkpart bootfs 10240s 131071s
```
We verify by running
```
(parted) print
```
On the authors's machine, the `parted` program display the following in the terminal
```
Model: Mass Storage Device (scsi)
Disk /dev/sdb: 31,9GB
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags: 

Number  Start   End     Size    File system  Name    Flags
 1      1049kB  2097kB  1049kB               fsbl1
 2      2097kB  3146kB  1049kB               fsbl2
 3      3146kB  5243kB  2097kB               fip
 4      5243kB  67,1MB  61,9MB               bootfs

(parted)  
```
Run this to quit `parted`
```
(parted) quit
```

Next, in the terminal, we format the 4th partition of our microSD card as an ext4 filesystem. This is where U-Boot environment `u-boot.env` is stored.
```
sudo mkfs.ext4 -L boot -O ^metadata_csum /dev/sdb4
```

> [!NOTE]
> If your device is `/dev/mmcblk0`, you can run `sudo mkfs.ext4 -L boot -O ^metadata_csum /dev/mmcblk0p4`

Write the TF-A binary in the two newly created `fsbl` partitions
```
sudo dd if=build/stm32mp1/release/tf-a-stm32mp157c-dk2.stm32 of=/dev/sdb1 bs=1M conv=fdatasync
sudo dd if=build/stm32mp1/release/tf-a-stm32mp157c-dk2.stm32 of=/dev/sdb2 bs=1M conv=fdatasync
```
Then write the FIP into the `fip` partition
```
sudo dd if=build/stm32mp1/release/fip.bin of=/dev/sdb3 bs=1M conv=fdatasync
```
Finally, run these commands before plugging the USB card reader out
```
sudo sync
sudo umount /dev/sdb*
sudo eject /dev/sdb
```

### Testing the bootloader

Insert our newly flashed microSD card into the microSD card of the board.
Connect a 5V-3A power supply into the `PWR_IN` of the board.
Run the following command to see things via serial console.
```
picocom -b 115200 /dev/ttyACM0
```

> [!TIP]
> You can open a new terminal session/window to run the `picocom` command, so that you can develop on your host machine on the first terminal session/window and watch the output on the second terminal/window session. The following image demonstrates the concept.
![two terminal sessions](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/09c1d44d-a619-41bc-8ca1-636124e551c9)

The output on the terminal should have the following after plugging in the microSD card and power supply
```
NOTICE:  CPU: STM32MP157CAC Rev.B
NOTICE:  Model: STMicroelectronics STM32MP157C-DK2 Discovery Board
NOTICE:  Board: MB1272 Var2.0 Rev.C-01
NOTICE:  BL2: v2.9(release):v2.9.0
NOTICE:  BL2: Built : 11:57:00, May 12 2024
NOTICE:  BL2: Booting BL32
NOTICE:  SP_MIN: v2.9(release):v2.9.0
NOTICE:  SP_MIN: Built : 11:56:52, May 12 2024


U-Boot 2023.04 (May 12 2024 - 18:03:17 +0200)

CPU: STM32MP157CAC Rev.B
Model: STMicroelectronics STM32MP157C-DK2 Discovery Board
Board: stm32mp1 in trusted mode (st,stm32mp157c-dk2)
Board: MB1272 Var2.0 Rev.C-01
DRAM:  512 MiB
Clocks:
- MPU : 650 MHz
- MCU : 208.878 MHz
- AXI : 266.500 MHz
- PER : 24 MHz
- DDR : 533 MHz
Core:  278 devices, 39 uclasses, devicetree: board
NAND:  0 MiB
MMC:   STM32 SD/MMC: 0
Loading Environment from EXT4... OK
In:    serial
Out:   serial
Err:   serial
Net:   eth0: ethernet@5800a000
Hit any key to stop autoboot:  0 
Boot over mmc0!
switch to partitions #0, OK
mmc0 is current device
STM32MP> 
```

Type this command to see available commands
```
STM32MP> help
```
Run this command to see the configuration settings that our U-Boot was compiled from
```
STM32MP> config
```
Run this command to display U-Boot Environment 
```
STM32MP> printenv
```

### Setting up Network on U-Boot Environment

`STM32MP>` is a prompt in Serial Communication to the board via picocom.

```
STM32MP> dhcp
```

```
STM32MP> printenv ipaddr
```

```
STM32MP> setenv serverip 192.168.0.102
```

```
STM32MP> saveenv
```

### Set up TFTP server

```
sudo apt install tftpd-hpa
```

```
sudo nano /srv/tftp/HelloWorld.txt
```

```
STM32MP> tftp 0xc2000000 HelloWorld.txt
```

```
STM32MP> md 0xc2000000
```
