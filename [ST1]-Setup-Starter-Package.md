As mentioned earlier, we use the **Starter Package** of the [STM32MP157x-DKx - software distributions](https://wiki.st.com/stm32mpu/wiki/STM32MP157x-DKx_-_software_distributions) with the release [STM32MPU-Ecosystem-v5.0.0](https://wiki.st.com/stm32mpu/wiki/STM32_MPU_ecosystem_release_note_-_v5.0.0) for our ${\color{green}target}$ (**STM32MP157C-DK2** Discovery kit).

Therefore, this Wiki page serves as a guide to set up **Starter Package** with **STM32MPU-Ecosystem-v5.0.0** for our ${\color{green}target}$.



# 1. Starter Package content

Briefly, **Starter Package** includes the software image for the **STM32MPU Embedded Software distribution**, which includes:
  * the binaries for the [OpenSTLinux distribution](https://wiki.st.com/stm32mpu/wiki/OpenSTLinux_distribution).
  * firmware example(s) for the [STM32Cube MPU Packages](https://wiki.st.com/stm32mpu/wiki/Category:STM32Cube_MPU_Packages).

The following image illustrates the concept. _Image source_: [Starter Package](https://wiki.st.com/stm32mpu/wiki/File:STM32_MPU_Embedded_Software_Starter_Package.png).

![STM32_MPU_Embedded_Software_Starter_Package](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/09d65853-5ccd-4c40-9540-652c31e57fed)



# 2. Setup

Make sure your workspace is setup as described in [this setup](https://github.com/sttinguye/esps_with_stm32mp1/wiki/1.-Setup-Workspace#22-maximal-setup). Additionally, you must install the _STM32CubeProgrammer_ as described in [this section](https://github.com/sttinguye/esps_with_stm32mp1/wiki/2.-Install-Tools-(optional)#1-stm32cubeprogrammer-stm32cubeprog).



# 3. Download software image

Go to [STM32MP1 OpenSTLinux Starter Package download page](https://www.st.com/en/embedded-software/stm32mp1starter.html#get-software).

Download **version 5.0.0** like in the following image. Recall that we are using release [STM32MPU-Ecosystem-v5.0.0](https://wiki.st.com/stm32mpu/wiki/STM32_MPU_ecosystem_release_note_-_v5.0.0).

![STM32MP1-Ecosystem-v5.0.0 download](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/511634e2-0e92-4c40-9109-9e94b97d4e32)

Normally, the software should be downloaded as a tarball file `en.flash-stm32mp1-openstlinux-6-1-yocto-mickledore-mp1-v23-06-21.tar.gz` in directory `$HOME/Downloads/`.

![downloaded STM32MP1-Ecosystem-v5.0.0 archive file](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/341dc809-69af-42f0-bc8a-bc056a4bbd48)

If that is the case, then on your ${\color{blue}host \space machine's \space terminal}$, type the following command to locate to directory `$HOME/Downloads/`
```
cd $HOME/Downloads/
```

Next, we move the tarball file `en.flash-stm32mp1-openstlinux-6-1-yocto-mickledore-mp1-v23-06-21.tar.gz` to our directory `$HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Starter-Package` created earlier.
```
mv en.flash-stm32mp1-openstlinux-6-1-yocto-mickledore-mp1-v23-06-21.tar.gz $HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Starter-Package
```

On your ${\color{blue}host \space machine's \space terminal}$, type the following commands to locate to directory `$HOME/STM32MPU_workspace/Starter-Package`:
```
cd $HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Starter-Package
```

Next, un-compress the tarball file `en.flash-stm32mp1-openstlinux-6-1-yocto-mickledore-mp1-v23-06-21.tar.gz` to get the binaries for the different partitions of the image, and the Flash layout files.
```
gzip -dc en.flash-stm32mp1-openstlinux-6-1-yocto-mickledore-mp1-v23-06-21.tar.gz | tar -xvzf -
```
Why the above command is more complex than a simpler one `tar xvf` is explained in this [forum answer](https://superuser.com/questions/841865/extracting-a-tar-gz-file-returns-this-does-not-look-like-a-tar-archive).

The binaries and the Flash layout files are in the directory `$HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Starter-Package/stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21/images/stm32mp1`. On your ${\color{blue}host \space machine's \space terminal}$, enter:
```
tree $HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Starter-Package/stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21/images/stm32mp1
```



# 4. Flash the image

To flash our ${\color{green}target}$ with the downloaded image, we will use the _STM32CubeProgrammer_ tool downloaded earlier.

To learn what partitions we are flashing on, visit the article [STM32 MPU Flash mapping](https://wiki.st.com/stm32mpu/wiki/STM32_MPU_Flash_mapping).

* **Step 1**: Make sure your workspace, which includes board connections, is setup as described in [this section](https://github.com/sttinguye/esps_with_stm32mp1/wiki/1.-Setup-Workspace#22-maximal-setup).

* **Step 2**: Set the boot switches (located at the back of the board) to the **OFF** position so that we are flashing not booting. _Image source:_ [STM32MP157x-DKx - hardware description](https://wiki.st.com/stm32mpu/wiki/STM32MP157x-DKx_-_hardware_description)

![STM32MP157C-DK2_jumper_flash](https://github.com/user-attachments/assets/035a57b0-01a8-4310-9a79-775f143c4700)

![boot mode](https://github.com/user-attachments/assets/1e96c24b-a2c9-48c3-ba71-7b36eab7a00c)

Note that "Boot 1" is grounded (always 0) on our ${\color{green}target}$.

* **Step 3**: Press the RESET button to reset the board.

After doing the 3 steps above. On ${\color{blue}host \space machine's \space terminal}$, go to the _Starter Package_ directory that contains the binaries and the Flash layout files.
```
cd $HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Starter-Package/stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21/images/stm32mp1
```

Check if the _STM32CubeProgrammer_ tool is installed and works or not.
```
export PATH=$HOME/STM32MPU_workspace/STM32MPU-Tools/STM32CubeProgrammer-2.17.0/bin:$PATH
STM32_Programmer_CLI --h
```

Your ${\color{blue}host \space machine's \space terminal}$ should display like the following image.

![STM32_Programmer_CLI --h](https://github.com/user-attachments/assets/c27afdb1-569c-403d-b267-c79343dfe39d)

We have the following command formula to flash our ${\color{green}target}$ (**please do not copy this command yet**):
```
STM32_Programmer_CLI -c port=<DEVICE_PORT_LOCATION> -w [<file.tsv>]
```
where:
* `<file.tsv>` is the path to the file with format `*.tsv`, which is a file format that _STM32CubeProgrammer_ uses to flash our SD card. To learn more about this, you can visit ST's article on [Flash programming principle](https://wiki.st.com/stm32mpu/wiki/STM32CubeProgrammer#Flash_programming_principles).
* `<DEVICE_PORT_LOCATION>` is which USB port we will use to flash our ${\color{green}target}$. How to find `<DEVICE_PORT_LOCATION>` will be discussed below.

On your ${\color{blue}host \space machine's \space terminal}$, find the `DEVICE_PORT_LOCATION` parameter value for the USB link.
```
STM32_Programmer_CLI -l usb
```

The terminal should show something like the following.

![STM32_Programmer_CLI -l usb](https://github.com/user-attachments/assets/e999e559-1333-41ab-8b5c-0e2f98438d4e)

As you can see from the above image, "Device Index: USB1" means that `DEVICE_PORT_LOCATION` is `usb1` (in lower case).

Additionally, our ${\color{green}target}$ is the **STM32MP157C-DK2** board. So we will use the file `flashlayout_st-image-weston/optee/FlashLayout_sdcard_stm32mp157c-dk2-optee.tsv`.

Now, we can flash our microSD card.
```
STM32_Programmer_CLI -c port=usb1 -w flashlayout_st-image-weston/optee/FlashLayout_sdcard_stm32mp157c-dk2-optee.tsv
```

A successful flashing outputs the following log:

> [!NOTE]
> Please note that the logs that you will obtain, might be slightly different, especially if you use a different software release.

```
      -------------------------------------------------------------------
                        STM32CubeProgrammer v2.17.0                  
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
Time elapsed during download operation: 00:00:01.867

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
Time elapsed during download operation: 00:00:02.184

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
Time elapsed during download operation: 00:00:00.139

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
Time elapsed during download operation: 00:00:00.153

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
Time elapsed during download operation: 00:00:00.878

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
Time elapsed during download operation: 00:00:48.219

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
Time elapsed during download operation: 00:00:12.505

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
Time elapsed during download operation: 00:08:08.042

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
Time elapsed during download operation: 00:01:47.037

RUNNING Program ... 
  PartID:      :0x13 
Start operation done successfully at partition 0x13
Flashing service completed successfully
```



# 5. Test the target with a newly flashed SD card


## 5.1. Boot the target

* **Step 1**: Make sure your workspace, which includes board connections, is setup as described in [this section](https://github.com/sttinguye/esps_with_stm32mp1/wiki/1.-Setup-Workspace#22-maximal-setup).

* **Step 2**: Set the boot switches (located at the back of the board) to the **ON** position so that we are booting not flashing. _Image source:_ [STM32MP157x-DKx - hardware description](https://wiki.st.com/stm32mpu/wiki/STM32MP157x-DKx_-_hardware_description)

![STM32MP157x-DKx_boot_switches_microSD_card](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/c22a45ba-935d-4dfe-98db-69738f02f09d)

The reason is that we want to set it to boot from SD card.

![boot mode](https://github.com/user-attachments/assets/5de5ab56-1343-426b-a61b-77331d572670)

* **Step 3**: Press RESET button of the board to reset it.

After few seconds, the board starts going through some screens.


## 5.2. Set up Terminal

Plug the **micro USB Type-B to USB Type-A cable** from your ${\color{blue}host \space machine}$ to the the ${\color{green}target}$'s port named `CN11`/`USB_STLINK`.

On ${\color{blue}host \space machine's \space terminal}$, enter:
```
sudo dmesg | grep tty
```

You should see `ttyACM0: USB ACM device` message appears. So our serial device is `/dev/ttyACM0`.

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


## 5.3. Target startup sequence 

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


## 5.4. Test basic commands

You can have a look at [OpenSTLinux directory structure](https://wiki.st.com/stm32mpu/wiki/OpenSTLinux_directory_structure) to know the structure.

On ${\color{green}target's \space terminal}$, enter:
```
root@stm32mp1:~# cat /etc/build
```
The above command displays distribution specific information.

On ${\color{green}target's \space terminal}$, enter:
```
root@stm32mp1:~# grep DISTRO_CODENAME /etc/build
```
The above command prints Yocto Project.

On ${\color{green}target's \space terminal}$, enter:
```
root@stm32mp1:~# cat /etc/os-release
```
The above command also prints distribution specific information.

On ${\color{green}target's \space terminal}$, enter:
```
root@stm32mp1:~# uname -a
```
The command above print system information.

On ${\color{green}target's \space terminal}$, enter:
```
root@stm32mp1:~# cat /proc/version
```
The command above print Linux kernel version and GCC version.

On ${\color{green}target's \space terminal}$, enter:
```
root@stm32mp1:~# df -h
```
The command above print the filesystems and their mountpoints.

On ${\color{green}target's \space terminal}$, enter:
```
root@stm32mp1:~# weston --version
```
The above command prints Weston version.

On ${\color{green}target's \space terminal}$, enter:
```
root@stm32mp1:~# gst-play-1.0 --version
```
The above command prints GStreamer version.

On ${\color{green}target's \space terminal}$, enter:
```
root@stm32mp1:~# cat /sys/kernel/debug/gc/version
```
The above command prints GPU version.

On ${\color{green}target's \space terminal}$, enter:
```
root@stm32mp1:~# ip addr show end0
```
The command above get board IP address.

The authors' ${\color{green}target's \space terminal}$ returns `inet 192.168.0.107/24`. So the ${\color{green}target}$'s local IP address is `192.168.0.107`. **Note that your terminal will return differently**.

We can make a ssh connection to the ${\color{green}target}$ by entering the following command on ${\color{blue}host \space machine's \space terminal}$.

On your ${\color{blue}host \space machine's \space terminal}$, enter:
```
ssh root@192.168.0.107
```

![ssh example](https://github.com/user-attachments/assets/0a57830d-0388-4aad-b22f-0d843c9f2718)



# 6. Transfer files over network (recommended method)

_This section is written based on ST's article on [how to transfer a file over network](https://wiki.st.com/stm32mpu/wiki/How_to_transfer_a_file_over_serial_console)_

## 6.1. Upload a file from your host machine to your target

On ${\color{blue}host \space machine's \space terminal}$, enter:
```
echo "scp example: from host PC to board" > ./example.txt
scp ./example.txt root@192.168.0.105:/home/root
```

On ${\color{green}target's \space terminal}$, enter:
```
root@stm32mp1:~# cat /home/root/example.txt
```

## 6.2. Download a file from your target to your host PC

On ${\color{green}target's \space terminal}$, enter:
```
root@stm32mp1:~# echo "scp example: from board to host PC" > /home/root/example.txt
```

On ${\color{blue}host \space machine's \space terminal}$, enter:
```
scp root@192.168.0.105:/home/root/example.txt ./
```


# 7. Transfer a file over serial console (not a recommended method)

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

## 7.1. Download a file from target to host machine

On ${\color{blue}host \space machine's \space terminal}$, enter the following command to get the file `/etc/hosts` from the board:
```
kermit kermit_ttyACM0.cfg -g /etc/hosts
```

## 7.2. Upload a file from host machine to target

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