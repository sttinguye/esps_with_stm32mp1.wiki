# 1. Introduction

As mentioned earlier, we use the **Starter Package** of the [STM32MP157x-DKx - software distributions](https://wiki.st.com/stm32mpu/wiki/STM32MP157x-DKx_-_software_distributions) with the release [STM32MPU-Ecosystem-v5.0.0](https://wiki.st.com/stm32mpu/wiki/STM32_MPU_ecosystem_release_note_-_v5.0.0) for our STM32MP157C-DK2 Discovery kit.

Therefore, this Wiki page serves as a guide to set up **Starter Package** with **STM32MPU-Ecosystem-v5.0.0** for our STM32MP157C-DK2.



# 2. Starter Package content

Starter Package includes:
* the software image for the STM32MPU Embedded Software distribution, which includes:
  * the binaries for the OpenSTLinux distribution 
  * firmware example(s) for the STM32Cube MPU Package
* the STM32CubeProgrammer tool to install this image on the STM32MP157C‐DK2

![STM32_MPU_Embedded_Software_Starter_Package](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/09d65853-5ccd-4c40-9540-652c31e57fed)

_Image source_: [Starter Package](https://wiki.st.com/stm32mpu/wiki/File:STM32_MPU_Embedded_Software_Starter_Package.png)



# 3. Install the tools


## 3.1. Install the STM32CubeProgrammer tool

Now, go to website [STM32CubeProgrammer software download page](https://www.st.com/en/development-tools/stm32cubeprog.html#get-software). This step requires you to create an ST account. Luckily, we can create a free ST account.

Download version **2.16.0** for **Linux** like in the following image. 

![STM32CubeProgrammer software v2.16.0 for Linux](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/88187d04-0f3f-4d11-951e-74084935a9f2)

Normally, the software should be downloaded as an archive file `en.stm32cubeprg-lin-v2-16-0.zip` in directory `$HOME/Downloads/`.

![downloaded archive file](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/0780c2af-a8f5-4287-8d1c-5755c026393f)

If that is the case, then on your terminal, type the following command to locate to directory `$HOME/Downloads/`
```
cd $HOME/Downloads/
```

Next, we move the archive file `en.stm32cubeprg-lin-v2-16-0.zip` to our directory `$HOME/STM32MPU_workspace/tmp` created earlier.
```
mv en.stm32cubeprg-lin-v2-16-0.zip $HOME/STM32MPU_workspace/tmp
```

On your terminal, type the following commands to locate to directory `$HOME/STM32MPU_workspace/tmp`.
```
cd $HOME/STM32MPU_workspace/tmp
```

Now, uncompress the archive file `en.stm32cubeprg-lin-v2-16-0.zip`.
```
unzip en.stm32cubeprg-lin-v2-16-0.zip
```
The above command should generate the STM32CubeProgrammer installers.

Execute this command to run the installer.
```
./SetupSTM32CubeProgrammer-2.16.0.linux
```

The following screenshots are obtained after executing the above command.

![loading screen](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/4a5fe52c-c929-4c87-bc50-f5bce9d84153)

![welcome page](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/0c108b3b-a67a-434b-b4c2-58d64ce9e904)

Click `Next` until you reach the "select installation path" screen.

Click on the `Browse...` button.

![installation path](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/321004be-0fdd-4e1b-a089-188566581642)

Select the path to `$HOME/STM32MPU_workspace/STM32MPU-Tools/STM32CubeProgrammer-2.16.0`. The following image shows what we did.

![choose installation path](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/0e3a0816-d604-4a6b-a53f-ccb0992e2a48)

When you reach the "Shortcuts setup" screen, just leave everything as default (don't change anything).

![Shortcuts setup screen](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/30aa5876-0263-4226-9d7c-fe9fb8e3c23b)

When you are done, next step is to add the STM32CubeProgrammer binary path to your PATH environment variable.
```
export PATH=$HOME/STM32MPU_workspace/STM32MPU-Tools/STM32CubeProgrammer-2.16.0/bin:$PATH
```

Execute this command to check if the STM32CubeProgrammer tool is properly installed.
```
STM32_Programmer_CLI --h
```

The terminal should return something like this:

![success installation](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/85b8022e-8bae-474d-a626-5c83b8529f3b)

After installation, the STM32CubeProgrammer shortcut in your Desktop would look greyed-out like the following image.

![greyed-out shortcut](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/3bf51e88-fcf8-4f3b-b0f3-36b49aa97950)

Just righ-click on it and choose "Allow Launching".

![Allow Launching](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/771211b2-2910-4d84-867e-1044c156e0e3)


## 3.2. Prepare USB serial link to flash using the STM32CubeProgrammer tool

Let's use the [USB in DFU mode](https://www.st.com/resource/en/application_note/an3156-usb-dfu-protocol-used-in-the-stm32-bootloader-stmicroelectronics.pdf) to flash the image on our microSD card.

On your terminal.

Install the libusb1.0 package, which already includes USB DFU mode.
```
sudo apt-get install libusb-1.0-0
```

Type the following commands to allow STM32CubeProgrammer to access the USB port.
```
cd $HOME/STM32MPU_workspace/STM32MPU-Tools/STM32CubeProgrammer-2.16.0/Drivers/rules
sudo cp *.* /etc/udev/rules.d/
```


# 4. Download the image and flash on the microSD card

## 4.1. Download image

Go to [STM32MP1 OpenSTLinux Starter Package download page](https://www.st.com/en/embedded-software/stm32mp1starter.html#get-software).

Download **version 5.0.0** like in the following image. Recalls that we are using release **STM32MP1-Ecosystem-v5.0.0**.

![STM32MP1-Ecosystem-v5.0.0 download](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/511634e2-0e92-4c40-9109-9e94b97d4e32)

Normally, the software should be downloaded as a tarball file `en.flash-stm32mp1-openstlinux-6-1-yocto-mickledore-mp1-v23-06-21.tar.gz` in directory `$HOME/Downloads/`.

![downloaded STM32MP1-Ecosystem-v5.0.0 archive file](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/341dc809-69af-42f0-bc8a-bc056a4bbd48)

If that is the case, then on your terminal, type the following command to locate to directory `$HOME/Downloads/`
```
cd $HOME/Downloads/
```

Next, we move the tarball file `en.flash-stm32mp1-openstlinux-6-1-yocto-mickledore-mp1-v23-06-21.tar.gz` to our directory `$HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Starter-Package` created earlier.
```
mv en.flash-stm32mp1-openstlinux-6-1-yocto-mickledore-mp1-v23-06-21.tar.gz $HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Starter-Package
```

On your terminal, type the following commands to locate to directory `$HOME/STM32MPU_workspace/Starter-Package` and then 
```
cd $HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Starter-Package
```

Next, uncompress the tarball file `en.flash-stm32mp1-openstlinux-6-1-yocto-mickledore-mp1-v23-06-21.tar.gz` to get the binaries for the different partitions of the image, and the Flash layout files.
```
gzip -dc en.flash-stm32mp1-openstlinux-6-1-yocto-mickledore-mp1-v23-06-21.tar.gz | tar -xvzf -
```
Why the above command is a little bit complex than the simple one (tar xvf) is in this [forum answer](https://superuser.com/questions/841865/extracting-a-tar-gz-file-returns-this-does-not-look-like-a-tar-archive).

The binaries and the Flash layout files are in the directory `$HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Starter-Package/stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21/images/stm32mp1`


## 4.2. Flash image

To flash our STM32MP157C-DK2 Discovery kit with the downloaded image, we will use the STM32CubeProgrammer downloaded earlier.

[STM32 MPU Flash mapping](https://wiki.st.com/stm32mpu/wiki/STM32_MPU_Flash_mapping) to know more about the supported Flash memory technologies, and the Flash partitions.

As explained in the [boot chain overview](https://wiki.st.com/stm32mpu/wiki/Boot_chain_overview), the optee boot chain is the default solution delivered by STMicroelectronics. Thus, the steps below use the image for the optee boot chain.

The following image demonstrate the steps (numbers on the image are the steps):

<ins>Step 1</ins>: Set the boot switches (located at the back of the board) to the OFF position.

![boot mode](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/a3dd5865-c2d3-4bb9-a10f-2aa53f4f8ff3)

"Boot 1" is grounded (always 0) on the Discovery kits

<ins>Step 2</ins>: Connect the USB Type-C™ (OTG) port to our Ubuntu 22.04 host machine.

<ins>Step 3</ins>: Insert the microSD card into the dedicated slot.

<ins>Step 4</ins>: Connect the power supply to the USB Type-C™ port.

<ins>Step 5</ins>: Press the reset button to reset the board.

![STM32MP157x-DKx_flashing_configuration](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/ccbbb808-c6ec-407a-8c60-a01d8cb96fd0)

Go to the Starter Package directory that contains the binaries and the Flash layout files.
```
cd $HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Starter-Package/stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21/images/stm32mp1
```

Check that the STM32CubeProgrammer tool is installed and accessible; if not, go to the installation procedure
```
export PATH=$HOME/STM32MPU_workspace/STM32MPU-Tools/STM32CubeProgrammer-2.16.0/bin:$PATH
STM32_Programmer_CLI --h
```

Get the device port location for the USB link
```
STM32_Programmer_CLI -l usb
```

The terminal should show something like the following
```
      -------------------------------------------------------------------
                        STM32CubeProgrammer v2.16.0
      -------------------------------------------------------------------

=====  DFU Interface   =====

Total number of available STM32 device in DFU mode: 1

  Device Index           : USB1
  USB Bus Number         : 003
  USB Address Number     : 001
  Product ID             : DFU in HS Mode @Device ID /0x500, @Revision ID /0x0000
  Serial number          : 002A001A3338510939303435
  Firmware version       : 0x0110
  Device ID              : 0x0500

```

Flash the microSD card with the image for the optee boot chain
```
STM32_Programmer_CLI -c port=usb1 -w flashlayout_st-image-weston/optee/FlashLayout_sdcard_stm32mp157c-dk2-optee.tsv
```

A successful flashing outputs the following log:

> [!NOTE]
> Please note that the logs that you will obtain, might be slightly different, especially if you use a different software release.

```
      -------------------------------------------------------------------
                        STM32CubeProgrammer v2.16.0                  
      -------------------------------------------------------------------



USB speed   : High Speed (480MBit/s)
Manuf. ID   : STMicroelectronics
Product ID  : DFU in HS Mode @Device ID /0x500, @Revision ID /0x0000
SN          : 002A001A3338510939303435
DFU protocol: 1.1
Board       : --
Device ID   : 0x0500
Device name : STM32MP15xx
Device type : MPU
Revision ID : --  
Device CPU  : Cortex-A7

Start Embedded Flashing service



Memory Programming ...
Opening and parsing file: tf-a-stm32mp157c-dk2-usb.stm32
  File          : tf-a-stm32mp157c-dk2-usb.stm32
  Size          : 220,40 KB 
  Partition ID  : 0x01 

Download in Progress:
[==================================================] 100% 

File download complete
Time elapsed during download operation: 00:00:01.718

RUNNING Program ... 
  PartID:      :0x01 
Start operation done successfully at partition 0x01


Memory Programming ...
Opening and parsing file: fip-stm32mp157c-dk2-optee.bin
  File          : fip-stm32mp157c-dk2-optee.bin
  Size          : 1,30 MB 
  Partition ID  : 0x03 

Download in Progress:
[==================================================] 100% 

File download complete
Time elapsed during download operation: 00:00:01.426

RUNNING Program ... 
  PartID:      :0x03 

Reconnecting the device ...

USB speed   : High Speed (480MBit/s)
Manuf. ID   : STMicroelectronics
Product ID  : USB download gadget@Device ID /0x500, @Revision ID /0x2000, @Name /STM32MP157CAC Rev.B,
SN          : 002A001A3338510939303435
DFU protocol: 1.1
Board       : --
Device ID   : 0x0500
Device name : STM32MP157CAC Rev.B
Device type : MPU
Device CPU  : Cortex-A7
Start operation done successfully at partition 0x03

Flashlayout Programming ...
[==================================================] 100% 
Running Flashlayout Partition ...

Reconnecting the device ...

USB speed   : High Speed (480MBit/s)
Manuf. ID   : STMicroelectronics
Product ID  : USB download gadget@Device ID /0x500, @Revision ID /0x2000, @Name /STM32MP157CAC Rev.B,
SN          : 002A001A3338510939303435
DFU protocol: 1.1
Board       : --
Device ID   : 0x0500
Device name : STM32MP157CAC Rev.B
Device type : MPU
Device CPU  : Cortex-A7
Flashlayout partition started successfully


Memory Programming ...
Opening and parsing file: tf-a-stm32mp157c-dk2-sdcard.stm32
  File          : tf-a-stm32mp157c-dk2-sdcard.stm32
  Size          : 220,42 KB 
  Partition ID  : 0x04 

Download in Progress:
[==================================================] 100% 

File download complete
Time elapsed during download operation: 00:00:00.103

RUNNING Program ... 
  PartID:      :0x04 
Start operation done successfully at partition 0x04


Memory Programming ...
Opening and parsing file: tf-a-stm32mp157c-dk2-sdcard.stm32
  File          : tf-a-stm32mp157c-dk2-sdcard.stm32
  Size          : 220,42 KB 
  Partition ID  : 0x05 

Download in Progress:
[==================================================] 100% 

File download complete
Time elapsed during download operation: 00:00:00.104

RUNNING Program ... 
  PartID:      :0x05 
Start operation done successfully at partition 0x05


Memory Programming ...
Opening and parsing file: metadata.bin
  File          : metadata.bin
  Size          : 96,00 B 
  Partition ID  : 0x06 

Download in Progress:
[==================================================] 100% 

File download complete
Time elapsed during download operation: 00:00:00.006

RUNNING Program ... 
  PartID:      :0x06 
Start operation done successfully at partition 0x06


Memory Programming ...
Opening and parsing file: metadata.bin
  File          : metadata.bin
  Size          : 96,00 B 
  Partition ID  : 0x07 

Download in Progress:
[==================================================] 100% 

File download complete
Time elapsed during download operation: 00:00:00.006

RUNNING Program ... 
  PartID:      :0x07 
Start operation done successfully at partition 0x07


Memory Programming ...
Opening and parsing file: fip-stm32mp157c-dk2-optee.bin
  File          : fip-stm32mp157c-dk2-optee.bin
  Size          : 1,30 MB 
  Partition ID  : 0x08 

Download in Progress:
[==================================================] 100% 

File download complete
Time elapsed during download operation: 00:00:00.645

RUNNING Program ... 
  PartID:      :0x08 
Start operation done successfully at partition 0x08


Memory Programming ...
Opening and parsing file: st-image-bootfs-openstlinux-weston-stm32mp1.ext4
  File          : st-image-bootfs-openstlinux-weston-stm32mp1.ext4
  Size          : 64,00 MB 
  Partition ID  : 0x10 

Download in Progress:
[==================================================] 100% 

File download complete
Time elapsed during download operation: 00:00:39.584

RUNNING Program ... 
  PartID:      :0x10 
Start operation done successfully at partition 0x10


Memory Programming ...
Opening and parsing file: st-image-vendorfs-openstlinux-weston-stm32mp1.ext4
  File          : st-image-vendorfs-openstlinux-weston-stm32mp1.ext4
  Size          : 16,00 MB 
  Partition ID  : 0x11 

Download in Progress:
[==================================================] 100% 

File download complete
Time elapsed during download operation: 00:00:09.622

RUNNING Program ... 
  PartID:      :0x11 
Start operation done successfully at partition 0x11


Memory Programming ...
Opening and parsing file: st-image-weston-openstlinux-weston-stm32mp1.ext4
  File          : st-image-weston-openstlinux-weston-stm32mp1.ext4
  Size          : 586,38 MB 
  Partition ID  : 0x12 

Download in Progress:
[==================================================] 100% 

File download complete
Time elapsed during download operation: 00:06:19.366

RUNNING Program ... 
  PartID:      :0x12 
Start operation done successfully at partition 0x12


Memory Programming ...
Opening and parsing file: st-image-userfs-openstlinux-weston-stm32mp1.ext4
  File          : st-image-userfs-openstlinux-weston-stm32mp1.ext4
  Size          : 128,00 MB 
  Partition ID  : 0x13 

Download in Progress:
[==================================================] 100% 

File download complete
Time elapsed during download operation: 00:01:21.861

RUNNING Program ... 
  PartID:      :0x13 
Start operation done successfully at partition 0x13
Flashing service completed successfully

```



# 5 Boot the board

Make sure the Switch is switched like the following image to boot the board.

![STM32MP157x-DKx_boot_switches_microSD_card](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/c22a45ba-935d-4dfe-98db-69738f02f09d)


## 5.1. Set up Terminal

Plug the micro USB Type-B to USB Type-A cable to the board's USB port, named CN11 (a.k.a ST-LINK). Run this command. You should see `/dev/ttyACM0` appears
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


# 6 Test

## 6.1. Basic commands

You can have a look at [OpenSTLinux directory structure](https://wiki.st.com/stm32mpu/wiki/OpenSTLinux_directory_structure) to know the structure.

On ${\color{green}target's \space terminal}$, enter:
```
root@stm32mp1:~# uname -a
```
The command above print system information.

On ${\color{green}target's \space terminal}$, enter:
```
root@stm32mp1:~# cat /proc/version
```
The command above print Linux kernel and GCC versions

On ${\color{green}target's \space terminal}$, enter:
```
root@stm32mp1:~# df -h
```
The command above print the amount of disk space available on all mounted file systems

On ${\color{green}target's \space terminal}$, enter:
```
root@stm32mp1:~# ip addr show end0
```
The command above get board IP address

The authors' ${\color{green}target's \space terminal}$ returns `inet 192.168.0.105/24`. So the ${\color{green}target}$'s local IP address is `192.168.0.105`. **Note that your terminal will return differently**.

We can make a ssh connection to the ${\color{green}target}$ by entering the following command on ${\color{blue}host \space machine's \space terminal}$:
```
ssh root@192.168.0.105
```


## 6.2. Transfer a file over network (recommended method for transferring a file)

_This section is written based on ST's article on [how to transfer a file over network](https://wiki.st.com/stm32mpu/wiki/How_to_transfer_a_file_over_serial_console)_

## 6.2.1. Upload a file from your host machine to your target

On ${\color{blue}host \space machine's \space terminal}$, enter:
```
echo "scp example: from host PC to board" > ./example.txt
scp ./example.txt root@192.168.0.105:/home/root
```

On ${\color{green}target's \space terminal}$, enter:
```
root@stm32mp1:~# cat /home/root/example.txt
```

## 6.2.2. Download a file from your target to your host PC

On ${\color{green}target's \space terminal}$, enter:
```
root@stm32mp1:~# echo "scp example: from board to host PC" > /home/root/example.txt
```

On ${\color{blue}host \space machine's \space terminal}$, enter:
```
scp root@192.168.0.105:/home/root/example.txt ./
```


## 6.3. Transfer a file over serial console (not a recommended method for transferring file)

_This section is written based on ST's article on [how to transfer a file over serial console](https://wiki.st.com/stm32mpu/wiki/How_to_transfer_a_file_over_serial_console)_

On ${\color{blue}host \space machine's \space terminal}$, enter:
```
sudo apt-get install ckermit
```

On ${\color{blue}host \space machine's \space terminal}$, enter:
```
sudo nano kermit_ttyACM0.cfg
```

On ${\color{blue}host \space machine's \space terminal}$, enter:
```
set line /dev/ttyACM0
set speed 115200
set carrier-watch off
set flow-control none
set prefixing all
set parity none
set stop-bits 1
set modem none
```

### 6.3.1. Download a file from target to host machine

On ${\color{blue}host \space machine's \space terminal}$, enter the following command to get the file `/etc/hosts` from the board:
```
kermit kermit_ttyACM0.cfg -g /etc/hosts
```

### 6.3.2. Upload a file from host machine to target

On ${\color{blue}host \space machine's \space terminal}$, enter the following command to put the local file `myfile.txt` on the board at specific location: `/home/root/` 
```
kermit kermit_ttyACM0.cfg -s myfile.txt
```

> [!NOTE]
> To close the kermit session properly, don't forget to run the following command: 
> ```
> kermit kermit_ttyACM0.cfg -f
> ```

> [!TIP]
> If you encounter this kind of message (or if the command line is stuck, and displays random characters) when executing a command like `kermit kermit_ttyACM0.cfg -s /etc/hosts`
> ```
> Locked by process 24320
> can't open device
> ```
> 
> Please kill/close the serial console application (picocom on Linux) 