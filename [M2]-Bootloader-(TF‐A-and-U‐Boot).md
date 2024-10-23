Recall from [earlier section about STM32MPU bootchain overview](https://github.com/sttinguye/esps_with_stm32mp1/wiki#123-trusted-bootchain-with-trusted-firware-a), we know the 2-stage boot sequence comprising of the **First Stage Boot Loader (FSBL)** and **Second Stage Boot Loader (SSBL)**.

Furthermore, since the birth of TF-A, ARM defined the 4 bootloader stages for `AArch32` processor: **BL1**, **BL2**, **BL32**, and **BL33**.

In our project:
* **FSBL** is **TF-A BL2**.
* **SSBL** is **TF-A BL33** (**U-Boot**).
* **TF-A BL32** is _SP_MIN_, a minimal TF-A built-in trusted runtime firmware that acts as a secure monitor that provides secure services (e.g., [SCMI](https://developer.arm.com/documentation/den0022/d/), [PSCI](https://developer.arm.com/documentation/den0022/d/), etc.) to non-secure OSs (e.g., Linux).

We will get, configure, compile, and install **TF-A**, which includes TF-A BL2 and SP_MIN (BL32), and **U-Boot**.



## Contents

1. **Setup** 

2. **Set up communication through serial port**

3. **Target startup sequence**

4. **U-Boot** \
   4.1. Get U-Boot from its source repository \
   4.2. U-Boot configuration \
   4.3. U-Boot compilation

5. **TF-A** \
   5.1. Get TF-A from its source repository \
   5.2. TF-A configuration and compilation

6. **Partition the SD card**

7. **Test the newly flashed SD card on the Target**

8. **Add command(s) to U-Boot Shell**

9. **Explore U-Boot Environment Variables**

10. **Setup Trivial File Transfer Protocol (TFTP) to download files from host machine to target**



## Set up

On ${\color{blue}host \space machine}$, go to `$HOME/STM32MPU_workspace/manual` directory.
```
cd $HOME/STM32MPU_workspace/manual
```

Create directory `bootloader`.
```
mkdir bootloader
```

Locate to directory `bootloader`.
```
cd bootloader
```



## Set up communication through serial port

Plug the **micro USB Type-B to USB Type-A** cable from the ${\color{blue}host \space machine}$ to the the ${\color{green}target}$'s port named `CN11`/`USB_STLINK`.

On your ${\color{blue}host \space machine's \space terminal}$, run this command.
```
sudo dmesg | grep tty
```
You should see `[ 1301.854501] cdc_acm 3-1:1.1: ttyACM0: USB ACM device` message appear. So our serial device is `/dev/ttyACM0`.

Run this command to install picocom, a program that communicates with the board through serial port.
```
sudo apt install picocom
```

Run this command to see who can read the serial console.
```
ls -l /dev/ttyACM0
```
You should see that only `root` and members of group `dialout` can read the serial console.

Therefore, you need to run this command to add yourself to the group `dialout`.
```
sudo adduser $USER dialout
```

Reboot the host machine to have everything up to date.

Start the serial communication with this command.
```
picocom -b 115200 /dev/ttyACM0
```

You can press a combination of `[Ctrl][a]` then `[Ctrl][x]` to exit the session.



## Target startup sequence 

After completing the above section, we have a complete ${\color{green}target}$ startup sequence to obtain ${\color{green}target's \space terminal}$.

We startup the ${\color{green}target}$ and obtain ${\color{green}target's \space terminal}$:

1. Make sure the Boot Switch `SW11` located at the back of ${\color{green}target}$ is switched ON like the following image. _Image source:_ [STM32MP157x-DKx - hardware description](https://wiki.st.com/stm32mpu/wiki/STM32MP157x-DKx_-_hardware_description).

![STM32MP157x-DKx_boot_switches_microSD_card](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/c22a45ba-935d-4dfe-98db-69738f02f09d)

The reason is that we want to set it to boot from SD card.

![boot mode](https://github.com/user-attachments/assets/5de5ab56-1343-426b-a61b-77331d572670)

2. Plug in the **micro USB Type-B to USB Type-A** cable from ${\color{blue}host \space machine}$ to ${\color{green}target}$'s `CN11`/`USB_STLINK` port. Connect the Ethernet cable from ${\color{green}target}$ to Ethernet Switch as described in [this setup](https://github.com/sttinguye/esps_with_stm32mp1/wiki/1.-Setup-Workspace#2-setup-your-real-life-workspace).

3. Open another ${\color{blue}host \space machine's \space terminal}$ window, run this command to set serial communication to the ${\color{green}target}$:
```
picocom -b 115200 /dev/ttyACM0
```

4. We obtain a ${\color{green}target's \space terminal}$.

5. Power on the ${\color{green}target}$ by connecting a 5V-3A power supply into `CN6` port.



## U-Boot


### Get U-Boot from its source repository

Download U-Boot. Make sure your are in `$HOME/STM32MPU_workspace/manual/bootloader` directory.
```
cd $HOME/STM32MPU_workspace/manual/bootloader
git clone https://gitlab.denx.de/u-boot/u-boot
cd u-boot
git checkout v2024.04
```


### Install necessary packages to build U-Boot

Run this command to install necessary packages to build U-Boot.
```
sudo apt install libssl-dev device-tree-compiler swig python3-distutils python3-dev python3-setuptools
```


### U-Boot configuration

Recall that we built our cross-compiling toolchain in directory `$HOME/x-tools`. So the cross compiling toolchain binaries are in directory `$HOME/x-tools/arm-esps-linux-musleabihf/bin`.
1. Therefore, before doing anything, we need to add the binaries to our `$PATH` to use the toolchain easily.
```
export PATH=$HOME/x-tools/arm-esps-linux-musleabihf/bin:$PATH
```
2. Then, we specify the cross-compiler prefix to the toolchain we built earlier, which is the tuple part before "gcc" in our cross-compiling executable name `arm-linux-gcc` in directory `$HOME/x-tools/arm-esps-linux-musleabihf/bin`.
```
export CROSS_COMPILE=arm-linux-
```

Similarly to what we did when we configure _crosstool-NG_ to build our cross-compiling toolchain, we load a default configuration for our ${\color{green}target}$.

[U-Boot documentation for STM32MP1xx boards](https://docs.u-boot.org/en/latest/board/st/stm32mp1.html#the-trusted-boot-chain-with-tf-a) recommends configuration `stm32mp15_defconfig`.

Run this command to show the pre-defined configurations for the STM32MP15.
```
ls -l configs | grep stm32mp15
```

We will load the default configuration `stm32mp15_defconfig`. 
```
make stm32mp15_defconfig
```

An `.config` configuration file based on this pre-defined configuration will be generated.

Run this command to further configure our `.config` configuration file.
```
make menuconfig
```

The _menuconfig_ will be displayed like the following image.

![U-Boot menuconfig](https://github.com/user-attachments/assets/3efbc937-5452-4c00-8b4b-7546bde4ba7f)

Now we will go to into some submenus to configure our toolchain.

In `Environment` submenu, we will configure U-Boot so that it stores its environment inside a file called `uboot.env` in an _ext4_ filesystem:
* ${\color{red}disable}$ `Environment is not stored`. We want changes to _U-Boot environment variables_ to be saved.

* ${\color{green}enable}$ `Environment is in a EXT4 filesystem`. This option means that we will store our _U-Boot environment variables_ in an EXT4 filesystem. Later when we partition our SD card, we will create one EXT4 partition and store _U-Boot environment variables_ to it.

* ${\color{red}disable}$ options for other storage:
  * `Environment is in an MMC device`
  * `Environment is in SPI flash`
  * `Environment in a UBI volume`.

  The following image shows example.

  ![sample 1](https://github.com/user-attachments/assets/b05a845d-6c54-4f46-8e33-68f05257d5e8)

* look for option `Name of the block device for the environment`, modify it to be `mmc`. `mmc` here means `<interface>` for SD card device. For example, `usb` would mean `<interface>` for USB device. Hence, this option means that we store _U-Boot environment variables_ in a SD card.
  
* look for option `Device and partition for where to store the environment in EXT4`, modify it to be `0:4`. We know that we store our _U-Boot environment variables_ in a SD card, but the question is store in which partition of which device (device 0 or device 1). `0:4` is based on the formula `<dev[:part]>`. `dev` means device number, so `0` means device number 0. `part` means partition number, so `4` means partition number 4. Hence, option `0:4` and `mmc` means that we store _U-Boot environment variables_ in the 4th partition of the first SD card device (SD card device 0). This is a foreshadow of what we will do next in the section where we partition our SD card into 4 partitions and the 4th partition is preserved for _U-Boot environment variables_.
  
* look for option `Name of the EXT4 file to use for the environment`, modify it to be `/uboot.env`. In the author's case, it already has that name but your case may or may not the same.

  The following image shows example.

  ![sample 2](https://github.com/user-attachments/assets/3e860ac9-ca9f-4c41-9e60-98386135f30c)

Exit to the main menu.

In `Device Drivers` submenu:
* In `Watchdog Timer Support` submenu:
  * ${\color{red}disable}$ `IWDG watchdog driver for STM32 MP's family`.

Save and exit, it will ask you confirm if you want to save into `.config` file. Choose OK.


### U-Boot compilation

Run this command to build U-Boot.
```
make DEVICE_TREE=stm32mp157c-dk2 -j8
```

The important result files are:
* `u-boot-nodtb.bin`: TF-A BL33, which is U-Boot (SSBL).
*  `u-boot.dtb`: U-Boot Device Tree.



## TF-A


### Get TF-A from its source repository

Download TF-A. Make sure your are in `$HOME/STM32MPU_workspace/manual/bootloader` directory.
```
cd $HOME/STM32MPU_workspace/manual/bootloader
git clone https://git.trustedfirmware.org/TF-A/trusted-firmware-a.git
cd trusted-firmware-a/
git checkout v2.9.0
```


### TF-A configuration and compilation

Add your cross-compiling toolchain binaries to our PATH to use your cross-compiling toolchain easily.
```
export PATH=$HOME/x-tools/arm-esps-linux-musleabihf/bin:$PATH
```

TF-A does not use `kconfig` for configuration like U-Boot and Linux kernel. Hence, there is **no** `make menuconfig` command. We configure TF-A by passing variables to `make` command.

Compile TF-A BL2 with these parameters.
```
make CROSS_COMPILE=arm-linux- \
     ARCH=aarch32 \
     ARM_ARCH_MAJOR=7 \
     PLAT=stm32mp1 \
     AARCH32_SP=sp_min \
     DTB_FILE_NAME=stm32mp157c-dk2.dtb \
     BL33=$HOME/STM32MPU_workspace/manual/bootloader/u-boot/u-boot-nodtb.bin \
     BL33_CFG=$HOME/STM32MPU_workspace/manual/bootloader/u-boot/u-boot.dtb \
     STM32MP_SDMMC=1 \
     fip all \
     -j8
```

Explanation of the parameters:
* `CROSS_COMPILE=arm-linux-`: cross-compiler prefix.
* `ARCH=aarch32`: CPU architecture, `aarch32` for ARM 32-bit CPU.
* `ARM_ARCH_MAJOR=7`: `7` for _ARMv7_.
* `PLAT=stm32mp1`: SoC family, `stm32mp1` means the STM32MP1 SoC family.
* `AARCH32_SP=sp_min`: Secure Payload, specific to ARMv7. `sp_min` is a built-in Secure Payload called _SP-MIN_ provided by TF-A.
* `DTB_FILE_NAME=stm32mp157c-dk2.dtb`: path to the Device Tree of our board, which is the STM32MP157C-DK2.
* `BL33=/path/to/u-boot-nodtb.bin`: path to TF-A BL33, which is U-Boot (SSBL).
* `BL33_CFG=/path/to/u-boot.dtb`: path to the U-Boot Device Tree.
* `STM32MP_SDMMC=1`, enable support for SD card in TF-A.
* `fip` means Firmware Image Package (FIP), a packaging format used by TF-A to package TF-A BL32 (_SP_MIN_), TF-A BL33 (U-Boot) and other elements. Read more about it [here](https://wiki.st.com/stm32mpu/wiki/How_to_configure_TF-A_FIP).

Build files are in `build/stm32mp1/release` directory. The important files are:
* `tf-a-stm32mp157c-dk2.stm32` file contains TF-A BL2 code.
* The FIP image `fip.bin` contains U-Boot and _SP_MIN_ (TF-A BL32).

Run this command to see the FIP image contents.
```
./tools/fiptool/fiptool info build/stm32mp1/release/fip.bin
```



## Partition the SD card

Our goal is to partition the SD card into 4 partitions:
* _fsbl1_ stores our FSBL, which is TF-A BL2. The reason is that the ROM code of STM32MP15 is programmed to find FSBL in partition _fsbl1_ (Source: [STM32MP1 SD-card memory mapping Wiki](https://wiki.stmicroelectronics.cn/stm32mpu/wiki/STM32_MPU_Flash_mapping#SD_card_memory_mapping)).
* _fsbl2_ also stores a copy of our FSBL because the [STM32MP1 SD-card memory mapping Wiki](https://wiki.stmicroelectronics.cn/stm32mpu/wiki/STM32_MPU_Flash_mapping#SD_card_memory_mapping) explains that _fsbl2_ acts as a backup partition for fail safe support.
* _fip_ stores our SSBL (U-Boot), and SP_MIN (TF-A BL32).
* _bootfs_ stores our _U-Boot Environment Variables_. In the next pages, we will add Linux kernel and Device Tree Blob (DTB) to partition _bootfs_ to boot Linux from SD card.

Plug the microSD card into your ${\color{blue}host \space machine}$.

On your ${\color{blue}host \space machine}$, run this command to show the connected drives to your computer
```
lsblk -o NAME,FSTYPE,SIZE,MOUNTPOINT,LABEL 
```

If your computer has a microSD card port/slot, it should display something like `mmcblk0`.

If your ${\color{blue}host \space machine}$ does not have a microSD card port/slot, you can put a microSD card into a USB card reader and plug it into your USB port, your terminal will display `sdb`.

In Linux terms, the `sdb` is called device `/dev/sdb` and `mmcblk0` is called device `/dev/mmcblk0`.

The authors used a USB card reader, so the device on the authors' machine is `/dev/sdb`.

> [!NOTE]
> From now, this page will refer to device `/dev/sdb` only. If you have `/dev/mmcblk0`, make the change accordingly.

Before doing anything, we need to check if there is any partition of the microSD card is mounted on the machine
```
mount
```

If the result of the command above display any partitions from the microSD card. For example `/dev/sdb4`.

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

The following image shows an example output.

![parted program](https://github.com/user-attachments/assets/20f5e9f9-0d8f-4ade-bffa-ea6016cac8a3)

Next we create a GPT partition table.

> [!IMPORTANT]
> Please don't copy the "(parted) " string into the terminal, we put it here for readability and demonstrate that we are using the `parted` program on the terminal.
```
(parted) mklabel gpt
```

The following image shows an example output.

![mklabel gpt](https://github.com/user-attachments/assets/089bdfa5-b24b-4e94-bab6-9d68aea8d81d)

Create the 4 partitions.
```
(parted) mkpart fsbl1 0% 4095s
(parted) mkpart fsbl2 4096s 6143s
(parted) mkpart fip 6144s 10239s
(parted) mkpart bootfs 10240s 131071s
```

The following image shows an example output.

![mkpart 4 partitions](https://github.com/user-attachments/assets/56a28799-540a-4fa6-b2db-c42b7bee035d)

We verify by running
```
(parted) print
```

On the authors' machine, the `parted` program display the following on the terminal.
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

The following image shows an example output.

![print parted](https://github.com/user-attachments/assets/2f6e5823-c0a6-4e22-8221-bacc1a878e1e)

Run this to quit `parted` program.
```
(parted) quit
```

Next, on the terminal of our ${\color{blue}host \space machine}$, we format the 4th partition of our microSD card as an `ext4` filesystem. This is where we store U-Boot environment variables `u-boot.env`.
```
sudo mkfs.ext4 -L boot -O ^metadata_csum /dev/sdb4
```

The `-O ^metadata_csum` option creates the filesystem but without enabling metadata checksum.

> [!NOTE]
> If your device is `/dev/mmcblk0`, you can run `sudo mkfs.ext4 -L boot -O ^metadata_csum /dev/mmcblk0p4`

Write the TF-A BL2 binaries into the two newly created _fsbl1_ and _fsbl2_ partitions
```
sudo dd if=build/stm32mp1/release/tf-a-stm32mp157c-dk2.stm32 of=/dev/sdb1 bs=1M conv=fdatasync
sudo dd if=build/stm32mp1/release/tf-a-stm32mp157c-dk2.stm32 of=/dev/sdb2 bs=1M conv=fdatasync
```

> [!NOTE]
> If your device is `/dev/mmcblk0`, you can run `sudo dd if=build/stm32mp1/release/tf-a-stm32mp157c-dk2.stm32 of=/dev/mmcblk0p1 bs=1M conv=fdatasync` and `sudo dd if=build/stm32mp1/release/tf-a-stm32mp157c-dk2.stm32 of=/dev/mmcblk0p2 bs=1M conv=fdatasync`.

Then write the FIP image `fip.bin` containing U-Boot and SP_MIN (BL32) into the `fip` partition.
```
sudo dd if=build/stm32mp1/release/fip.bin of=/dev/sdb3 bs=1M conv=fdatasync
```

> [!NOTE]
> If your device is `/dev/mmcblk0`, you can run `sudo dd if=build/stm32mp1/release/fip.bin of=/dev/mmcblk0p3 bs=1M conv=fdatasync`.

Run these commands before plugging the USB card reader out
```
sudo sync
sudo umount /dev/sdb*
sudo eject /dev/sdb
```

Finally, plug out the SD card.



## Test the SD card on the target

Insert our newly flashed microSD card into the microSD card slot of our ${\color{green}target}$ (STM32MP157C-DK2 board).

Startup the ${\color{green}target}$ as described in [Target startup sequence](https://github.com/sttinguye/esps_with_stm32mp1/wiki/%5BM2%5D-Bootloader-(TF%E2%80%90A-and-U%E2%80%90Boot)#target-startup-sequence).

> [!TIP]
> You can open a second terminal window to run the `picocom -b 115200 /dev/ttyACM0` command, so that you use the first terminal window as a ${\color{blue}host \space machine's \space terminal}$ and use the second terminal window as a ${\color{green}target's \space terminal}$. The following image demonstrates the concept.
>
>![open a 2nd terminal window](https://github.com/user-attachments/assets/6b577471-4bae-4fdd-92f5-4aed7bde1b20)
>
>![two terminal sessions](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/09c1d44d-a619-41bc-8ca1-636124e551c9)

> [!IMPORTANT]
> From now, we will type commands on a terminal session for our ${\color{green}target}$. Please watch out, as we will make very clear on which terminal session we will type commands on: the ${\color{blue}host \space machine's \space terminal}$ terminal or ${\color{green}target's \space terminal}$.

The output on ${\color{green}target's \space terminal}$ should have the following printout after plugging in the microSD card and power supply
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

> [!NOTE]
> From this step, you will see that the commands for ${\color{green}target's \space terminal}$ will have the prompt `STM32MP>`. Please do not copy the prompt "STM32MP> " to the ${\color{green}target's \space terminal}$.

On ${\color{green}target's \space terminal}$, type this command to see available commands.
```
STM32MP> help
```

On ${\color{green}target's \space terminal}$, run this command to see the configuration settings that our U-Boot was compiled from.
```
STM32MP> config
```

${\color{green}target's \space terminal}$ should display `Unknown command 'config' - try 'help'`.

On ${\color{green}target's \space terminal}$, run this command to display U-Boot Environment.
```
STM32MP> printenv
```

On ${\color{green}target's \space terminal}$, turn off the ${\color{green}target}$ by running this command.
```
STM32MP> poweroff
```

Plug out the power cable of the ${\color{green}target}$ to shut it down completely.

Finally, plug out the SD card.



## Add commands to the U-Boot Shell

As mentioned above when we enter command `config` into the ${\color{green}target's \space terminal}$, an error message saying `Unknown command 'config' - try 'help'` appears. So we will add that command to our U-Boot Shell by configuring and compiling U-Boot again.

Furthermore, recall that the image file `fip.bin` containing U-Boot is generated from the compilation of TF-A. So we have to also compile TF-A again.

Lastly, we have to update the _fip_ partition on the SD card again with the new `fip.bin` image.


### Configure and compile U-Boot again

On ${\color{blue}host \space machine's \space terminal}$, type this command to locate to `$HOME/STM32MPU_workspace/manual/bootloader/u-boot` directory.
```
cd $HOME/STM32MPU_workspace/manual/bootloader/u-boot
```

Recall that we built our cross-compiling toolchain in directory `$HOME/x-tools`. So the cross compiling toolchain binaries are in directory `$HOME/x-tools/arm-esps-linux-musleabihf/bin`.
1. Therefore, before doing anything, we need to add the binaries to our `$PATH` to use the toolchain easily.
```
export PATH=$HOME/x-tools/arm-esps-linux-musleabihf/bin:$PATH
```
2. Then, we specify the cross-compiler prefix to the toolchain we built earlier, which is the tuple part before "gcc" in our cross-compiling executable name `arm-linux-gcc` in directory `$HOME/x-tools/arm-esps-linux-musleabihf/bin`.
```
export CROSS_COMPILE=arm-linux-
```

Run this command to configure our `.config` configuration file again.
```
make menuconfig
```

Enter `Command line interface` submenu:
* Enter option `Info commands`:
  * ${\color{green}enable}$ `config` command.

    The following image shows an example.

    ![enable info command](https://github.com/user-attachments/assets/b9e72662-a0dd-42fa-8922-28a04fe80622)

Save and Exit _menuconfig_.

On ${\color{blue}host \space machine's \space terminal}$, run this command to compile U-Boot again.
```
make DEVICE_TREE=stm32mp157c-dk2 -j8
```


### Compile TF-A again

On ${\color{blue}host \space machine's \space terminal}$, type this command to locate to `$HOME/STM32MPU_workspace/manual/bootloader/trusted-firmware-a/` directory.
```
cd $HOME/STM32MPU_workspace/manual/bootloader/trusted-firmware-a/
```

Recall that TF-A does not use `kconfig` for configuration like U-Boot and Linux kernel. Hence, there is no `make menuconfig` command.

A re-compilation of TF-A means that we must also configure TF-A by passing the variables to the `make` command.
```
make CROSS_COMPILE=arm-linux- \
     ARCH=aarch32 \
     ARM_ARCH_MAJOR=7 \
     PLAT=stm32mp1 \
     AARCH32_SP=sp_min \
     DTB_FILE_NAME=stm32mp157c-dk2.dtb \
     BL33=$HOME/STM32MPU_workspace/manual/bootloader/u-boot/u-boot-nodtb.bin \
     BL33_CFG=$HOME/STM32MPU_workspace/manual/bootloader/u-boot/u-boot.dtb \
     STM32MP_SDMMC=1 \
     fip all \
     -j8
```


### Update the _fip_ partition on the SD card again with the new `fip.bin` image

Plug in the microSD card into your ${\color{blue}host \space machine}$.

On your ${\color{blue}host \space machine's \space terminal}$, run this command to show the connected drives to your computer
```
lsblk -o NAME,FSTYPE,SIZE,MOUNTPOINT,LABEL 
```

The authors' ${\color{blue}host \space machine's \space terminal}$ displays like the following image.

![example boot partition image](https://github.com/user-attachments/assets/ad5fd456-e6ec-4f2a-bd82-8947976d286b)

We run this command to un-mount all partitions.
```
sudo umount /dev/sdb*
```

We only need to update the _fip_ partition on the SD card again with the new `fip.bin` image.
```
sudo dd if=build/stm32mp1/release/fip.bin of=/dev/sdb3 bs=1M conv=fdatasync
```

Run these commands before plugging the USB card reader out
```
sudo sync
sudo umount /dev/sdb*
sudo eject /dev/sdb
```

Finally, plug out the SD card.


### Test the SD card with the newly added command

Insert the newly flashed microSD card into the microSD card slot (a.k.a. port `CN15`) of our ${\color{green}target}$.

Startup the ${\color{green}target}$ as described in [Target startup sequence](https://github.com/sttinguye/esps_with_stm32mp1/wiki/%5BM2%5D-Bootloader-(TF%E2%80%90A-and-U%E2%80%90Boot)#target-startup-sequence) to obtain a ${\color{green}target's \space terminal}$.

On ${\color{green}target's \space terminal}$, type command `config` again to test if we successfully add it to the U-Boot shell.
```
STM32MP> config
```

The ${\color{green}target's \space terminal}$ should print configuration settings that our U-Boot was compiled from.

![output of config command](https://github.com/user-attachments/assets/61c98ea8-9d9b-4b6d-9633-114d4a2da6d9)



## Explore the U-Boot environment

Now we can explore some commands of the U-Boot Shell.

${\color{green}target's \space terminal}$, enter this command to show partition table.
```
STM32MP> mmc part
```
You should see the 4 partitions and their labels.

${\color{green}target's \space terminal}$, enter this command to list .
```
STM32MP> ls mmc 0:4
```
You should see the file `uboot.env`; this is the file that store _U-Boot environment variables_.

On ${\color{green}target's \space terminal}$, type:
```
STM32MP> setenv foo 0
```

On ${\color{green}target's \space terminal}$, type:
```
printenv foo
```

The ${\color{green}target's \space terminal}$ should print `foo=0`

**Now, press the RESET button of the ${\color{green}target}$.**

On ${\color{green}target's \space terminal}$, try:
```
STM32MP> printenv foo
```

The ${\color{green}target's \space terminal}$ should print `## Error: "foo" not defined`.

The reason is that we have not saved it. We must save it after setting it.

On ${\color{green}target's \space terminal}$, type:
```
STM32MP> setenv foo 0
STM32MP> saveenv
```

**Now, press the RESET button of the ${\color{green}target}$.**

On ${\color{green}target's \space terminal}$, try:
```
STM32MP> printenv foo
```

The ${\color{green}target's \space terminal}$ should print `foo=0`

Now, reset everything to default.
```
STM32MP> env default -a
STM32MP> saveenv
```



## Set up Trivial File Transfer Protocol Protocol (TFTP) to download files from host machine to target

> [!IMPORTANT]
> This section involves local IP address, which means do not copy the exact local IP address shown here into your command. Please read carefully.

As we can see, plugging the SD card out of the ${\color{green}target}$, then plugging it into the ${\color{blue}host \space machine}$, flashing it again, and plugging it back to the ${\color{green}target}$ are no fun and very prone to errors.

Hence, we will use TFTP protocols to download files from ${\color{blue}host \space machine}$ to ${\color{green}target}$.

Before we begin, please make sure that your setup is similar to the setup mentioned in [this section](https://github.com/sttinguye/esps_with_stm32mp1/wiki/1.-Setup-Workspace#2-setup-your-real-life-workspace).


### Obtain local IP addresses

On ${\color{green}target's \space terminal}$, enter:
```
STM32MP> dhcp
```

Next, on ${\color{green}target's \space terminal}$, enter:
```
STM32MP> printenv ipaddr
```

The authors' ${\color{green}target's \space terminal}$ prints `ipaddr=192.168.0.103`.

Your ${\color{green}target's \space terminal}$ will print **differently**.

For the simplicity, we will assume you will also obtain `ipaddr=192.168.0.103` on your ${\color{green}target's \space terminal}$. Please make the change accordingly.

Now, on your ${\color{blue}host \space machine's \space terminal}$, type this command to find your local IP address.
```
ip a
```

The authors' ${\color{blue}host \space machine's \space terminal}$ prints address `192.168.0.102`.

Your ${\color{blue}host \space machine's \space terminal}$ will print **differently**.

For the simplicity, we will assume you will also obtain `192.168.0.102` on your ${\color{blue}host \space machine's \space terminal}$. Please make the change accordingly.

On ${\color{green}target's \space terminal}$, enter:
```
STM32MP> setenv serverip 192.168.0.102
```

This command make our ${\color{blue}host \space machine}$ the TFTP server.

Finally, always remember to save it.
```
STM32MP> saveenv
```


### Set up TFTP server and TFTP client

Install TFTP server on our ${\color{blue}host \space machine}$.
```
sudo apt install tftpd-hpa
```

TFTP client is already integrated into U-Boot itself so we do not need to set up TFTP client.


### Test TFTP

On our ${\color{blue}host \space machine}$, all files in `/srv/tftp/` directory can be downloaded to the client through TFTP.

On your ${\color{blue}host \space machine's \space terminal}$, create a simple text file `HelloWorld.txt`.
```
sudo nano /srv/tftp/HelloWorld.txt
```

Type in a simple text.
```
hello world!
```

Press the keyboard combination `[Ctrl] + [x]`. Terminal will ask yer or no, type "y" and press enter.

On your ${\color{green}target's \space terminal}$, type:
```
STM32MP> tftp 0xc2000000 HelloWorld.txt
```

This command download the text file `HelloWorld.txt` from directory `/srv/tftp/` of our ${\color{blue}host \space machine}$ to ${\color{green}target}$'s memory at location `0xc2000000`.

Finally, we can test by printing the values of memory cells from address `0xc2000000` by running this command on ${\color{green}target's \space terminal}$.
```
STM32MP> md 0xc2000000
```

The following image shows an example output.

![example output tftp](https://github.com/user-attachments/assets/5f18b1b6-0493-432f-b748-4d2feded573c)