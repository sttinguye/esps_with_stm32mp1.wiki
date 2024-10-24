So far, we have been using TFTP protocol to download Linux kernel to our ${\color{green}target}$ to boot it and then we use NFS as our root filesystem. We have used network-related protocols to ease the development phase and avoid plugging the SD card in and out. Now, we need a complete system in SD card. So this is what we are going to do in this page.



## Contents

1. **Check what filesystems are enabled**

2. **Add partitions to our SD card**

3. **Mix read-only and read-write filesystems** \
   3.1. Create SquashFS filesystem \
   3.2. Use the SquashFS partition as root filesystem  

4. **Put a complete system in the SD card** \
   4.1. Copy the Linux kernel and DTB to SD card \
   4.2. Load Linux kernel and DTB from SD card \



## Check what filesystems are enabled

Startup the ${\color{green}target}$ as described in [Target startup sequence](https://github.com/sttinguye/esps_with_stm32mp1/wiki/%5BM2%5D-Bootloader-(TF%E2%80%90A-and-U%E2%80%90Boot)#target-startup-sequence) to obtain a ${\color{green}target's \space terminal}$.

First we make sure that _SquashFS_ and _ext4_ are enabled in our Linux kernel.

There are generally 2 ways to check what filesystems are enabled: check from ${\color{green}target}$, and check from ${\color{blue}host \space machine}$.

1. Checking from ${\color{green}target}$ is straightforward:
```
~ # cat /proc/filesystems
```
Find `squashfs` and `ext4` in the texts the terminal returns. You can also use `cat /proc/filesystem | grep squashfs` to find faster.

2. Checking from ${\color{blue}host \space machine}$ requires more steps.

On your ${\color{blue}host \space machine}$, locate to directory `$HOME/STM32MPU_workspace/manual/kernel/linux/`, which we store our kernel:
```
cd $HOME/STM32MPU_workspace/manual/kernel/linux/
```

On your ${\color{blue}host \space machine's \space terminal}$, you can check if _SquashFS_ is enabled by:
```
cat .config | grep SQUASHFS
```

On your ${\color{blue}host \space machine's \space terminal}$, you can check if _ext4_ is enabled by:
```
cat .config | grep EXT4
```

Otherwise, we can go the old way we usually do, going to _menuconfig_.

Recall that we built our cross-compiling toolchain in directory `$HOME/x-tools`. So the cross compiling toolchain binaries are in directory `$HOME/x-tools/arm-esps-linux-musleabihf/bin`.
1. Therefore, before doing anything, we need to add the binaries to our `$PATH` to use the toolchain easily.
```
export PATH=$HOME/x-tools/arm-esps-linux-musleabihf/bin:$PATH
```
2. Then, we specify the cross-compiler prefix to the toolchain we built earlier, which is the tuple part before "gcc" in our cross-compiling executable name `arm-linux-gcc` in directory `$HOME/x-tools/arm-esps-linux-musleabihf/bin`.
```
export CROSS_COMPILE=arm-linux-
```
3. Additionally, we need to specify which architecture to build for:
```
export ARCH=arm
```

${\color{blue}host \space machine's \space terminal}$, enter:
```
make menuconfig
```

In `File systems` submenu:
* Confirm that `The Extended 4 (ext4) filesystem` is ${\color{green}enabled}$.
* Under `Miscellaneous filesystems`:
  * Confirm that `SquashFS 4.0 - Squashed file system support` is ${\color{green}enabled}$.

**In the authors' case, we did not have to change anything because _SquashFS_ and _ext4_ support are enabled by default.**

> [!NOTE]
> However, if that is not the case for you (i.e., you make any changes), save and exit _menuconfig_. Additionally, you can save your configs to add it to Git (Git will not track `.config` file) by following [this guide](https://github.com/sttinguye/esps_with_stm32mp1/wiki/%5BM3%5D-Linux-kernel#tips-regarding-menuconfig).
> 
> Then compile the kernel:
> ```
> make -j8
> ```
> 
> First remove the old compressed kernel image file `zImage` and compiled Device Tree Blob `stm32mp157c-dk2.dtb`.
> ```
> sudo rm /srv/tftp/zImage /srv/tftp/stm32mp157c-dk2.dtb
> ```
>
> Now update the new `zImage` and `stm32mp157c-dk2.dtb` to directory `/srv/tftp/`.
> ```
> sudo cp $HOME/STM32MPU_workspace/manual/kernel/linux/arch/arm/boot/zImage /srv/tftp/
> sudo cp $HOME/STM32MPU_workspace/manual/kernel/linux/arch/arm/boot/dts/st/stm32mp157c-dk2.dtb /srv/tftp/
> ```
>
> List the content of directory `/srv/tftp/` to check the files:
> ```
> ls -l /srv/tftp/
> ```
>
> Finally, reset ${\color{green}target}$ then check the command `cat /proc/filesystems` again.



## Add partitions to our SD card

Recall in [previous section where we partition our SD card for the first time](https://github.com/sttinguye/esps_with_stm32mp1/wiki/%5BM2%5D-Bootloader-(TF%E2%80%90A-and-U%E2%80%90Boot)#partition-the-sd-card), we partition our SD card into 4 partitions: _fsbl1_, _fsbl2_, _fip_, and _bootfs_:
* _fsbl1_ stores our FSBL, which is TF-A BL2. The reason is that the ROM code of STM32MP15 is programmed to find FSBL in partition _fsbl1_ (Source: [STM32MP1 SD-card memory mapping Wiki](https://wiki.stmicroelectronics.cn/stm32mpu/wiki/STM32_MPU_Flash_mapping#SD_card_memory_mapping)).
* _fsbl2_ also stores a copy of our FSBL because the [STM32MP1 SD-card memory mapping Wiki](https://wiki.stmicroelectronics.cn/stm32mpu/wiki/STM32_MPU_Flash_mapping#SD_card_memory_mapping) explains that _fsbl2_ acts as a backup partition for fail safe support.
* _fip_ stores our SSBL (U-Boot), and SP_MIN (TF-A BL32).
* _bootfs_ stores our _U-Boot Environment Variables_.

We can easily check this on our ${\color{green}target}$:
```
~# cat /proc/partitions
```

Your ${\color{green}target's \space terminal}$ should return like the following image:

![image](https://github.com/user-attachments/assets/350f896a-bcfc-4740-8f14-59b1e6b50631)

`mmcblk0` is the entire SD card device. `mmcblk0p1` is the first partition of `mmcblk0` and so on.

You may find it confusing that you remember earlier when we partition the SD card, we partitioned the device `/dev/sdb` not `/dev/mmcblk0`. Recall that the authors' ${\color{blue}host \space machine}$ does not have SD card slot, so we used SD card reader. Hence, on the authors' ${\color{blue}host \space machine}$, our SD card device is `/dev/sdb`. If your ${\color{blue}host \space machine}$ has a SD card slot, then your SD device will **likely** be `/dev/mmcblk0`.

Now, we will add the 5th and 6th partition: _rootfs_, _data_:
* _rootfs_, as the name suggests, stores root filesystem.
* _data_ stores the rest.

On your ${\color{green}target's \space terminal}$, shutdown the ${\color{green}target}$:
```
~# halt
```

**Shutdown your ${\color{green}target}$ by using `halt` command then powering it off. Plug the SD card out of your ${\color{green}target}$ and plug the SD card into your  ${\color{blue}host \space machine}$**

Recall that the authors' ${\color{blue}host \space machine}$ does not have SD card slot, so we used SD card reader. Hence our SD card device is `/dev/sdb`. If your ${\color{blue}host \space machine}$ has a SD card slot, then your SD device will **likely** be `/dev/mmcblk0`.

On your ${\color{blue}host \space machine's \space terminal}$, run this command to un-mount all partitions of SD card device `/dev/sdb`:
```
sudo umount /dev/sdb*
```

Next, activate `parted` program:
```
sudo parted /dev/sdb
```

Add a partition for root filesystem (of size 8Mb):
```
(parted) mkpart rootfs 131072s 147455s
```

Add a partition for data filesystem. This partition spans the rest of the SD card: 
```
(parted) mkpart data 147456s 100%
```

We verify by running
```
(parted) print
```

Your terminal should print the following:

![parted program print result](https://github.com/user-attachments/assets/487bb904-2942-4f80-98b7-21cf9aa293dc)

Quit `parted` program:
```
(parted) quit
```

Next, on your ${\color{blue}host \space machine's \space terminal}$, create an empty _ext4_ filesystem on the sixth partition (partition _data_) of the SD card:
```
sudo mkfs.ext4 -L data -E nodiscard /dev/sdb6
```
* option `-L data` sets the label `data` for the filesystem.
* option `-E nodiscard` tells `mkfs.ext4` to **not** attempt to discard blocks at _mkfs_ time. 

Now, we will test our partition _data_ (_ext4_ filesystem) by copying a simple text file to it.

When you want to copy a typical file, which is not a filesystem image, to a filesystem, you must mount the filesystem:
* <ins>Step 1</ins>: create a _mount point_ on our ${\color{blue}host \space machine}$ if you have not done so.
```
sudo mkdir /mnt
sudo mkdir /mnt/usbkey
```
* <ins>Step 2</ins>: mount our 6th partition (partition _data_) on `/mnt/usbkey/`.
```
sudo mount -t ext4 /dev/sdb6 /mnt/usbkey
```

The contents of _mount point_ `/mnt/usbkey` reflect the contents of partition _data_ (_ext4_ filesystem).

We create a simple text file on partition _data_:
```
cd /mnt/usbkey
sudo nano textfile.txt
```

Put a simple "hello world!" text in it. 
```
hello world!
```
To save and exit, press the keyboard combination `[Ctrl] + [x]`. Terminal will ask yer or no, type "y" and press `[Enter]`.

Check content of partition _data_.
```
ls /mnt/usbkey/
```
You should see there are `lost+found` directory and the text file `textfile.txt`.

Execute this command to see the content of text file `textfile.txt`.
```
cat /mnt/usbkey/textfile.txt
```

Unmount partition _data_, which is the 6th partition.
```
cd
sudo umount /dev/sdb6
```

Run these commands before plugging the SD card reader out.
```
sudo sync
sudo umount /dev/sdb*
sudo eject /dev/sdb
```

Plug the SD card out of your ${\color{blue}host \space machine}$, and plug it in your ${\color{green}target}$. Power on your ${\color{green}target}$.

On your ${\color{green}target}$, check the partitions:
```
~# cat /proc/partitions
```

Your ${\color{green}target's \space terminal}$ should return result like the following image.

![6 partitions](https://github.com/user-attachments/assets/17d6383a-a5f6-4ced-817e-fd25e394044d)

You should see 6 partitions of device `mmcblk0`. Again, you may find it confusing that you remember earlier when we partitioned the SD card, we partitioned the device `/dev/sdb` not `/dev/mmcblk0`. Recall that the authors' ${\color{blue}host \space machine}$ does not have SD card slot, so they used SD card reader. Hence, on the authors' ${\color{blue}host \space machine}$, the SD card device is `/dev/sdb`. If your ${\color{blue}host \space machine}$ has a SD card slot, then your SD device will **likely** be `/dev/mmcblk0`.

Next, we will create a `data` directory on our ${\color{green}target}$ and mount the 6th partition of SD card (partition _data_) on this directory.

On your ${\color{green}target's \space terminal}$, create a `data` directory:
```
~# cd
~# mkdir data
```

We will mount the 6th partition of device `mmcblk0`, which is partition _data_, on _mount point_ `/files`.
```
~# mount -t ext4 /dev/mmcblk0p6 /data
```

Check if the partition is mounted by executing this command:
```
~# mount
```
Your ${\color{green}target's \space terminal}$ should return a line `/dev/mmcblk0p6 on /files type ext4 (rw,relatime)`.

Check the contents of `/data`:
```
~# ls /data
```
You should see there are a `lost+found` directory and a text file `textfile.txt`.

Execute this command to see the content of text file `textfile.txt`.
```
~# cat /data/textfile.txt
```

To unmount the 6th partition of SD card (partition _data_), we can execute these commands:
```
~# cd
~# umount /dev/mmcblk0p6
~# sync
```

We would like the target to auto-mount `/dev/mmcblk0p6` on directory `/data`. To do this, simply add the line `mount -t ext4 /dev/mmcblk0p6 /data` to `$HOME/STM32MPU_workspace/manual/nfsroot/etc/init.d/rcS` file. ${\color{blue}host \space machine's \space terminal}$, enter:
```
sudo nano $HOME/STM32MPU_workspace/manual/nfsroot/etc/init.d/rcS
```

Add 1 line:
```
mount -t ext4 /dev/mmcblk0p6 /data
```
Save and exit.



## Mix read-only and read-write filesystems

It is a good idea to divide your block storage into:
* A compressed, **read-only** partition such as _SquashFS_ is commonly used for the root filesystem (including binaries and the kernel). The compression helps save space, while the read-only access protects your system against errors and data corruption.
* A **read-write** partition with a journaled filesystem, such as ext4, is utilized for storing user or configuration data. The journaling feature ensures the integrity of the filesystem following power outages or crashes.
* RAM storage for temporary files such as _tmpfs_.

The following image illustrates the concept. Image source: [bootlin Embedded Linux training](https://bootlin.com/training/embedded-linux/).

![mix read-only and read-write filesystems](https://github.com/user-attachments/assets/9722fcff-0d5a-4110-8918-c0f965bf298d)


### Create SquashFS filesystem

First, we need to install `squashfs-tools` package. 

On your ${\color{blue}host \space machine's \space terminal}$, enter:
```
sudo apt install squashfs-tools
```

We must create an _SquashFS_ image out of an existing directory because _SquashFS_ filesystem is read-only. Hence, creating an empty _SquashFS_ filesystem is useless.

Therefore, we will store our root filesystem in a _SquashFS_ filesystem in the 5th partition of the SD card (partition _rootfs_).

On your ${\color{blue}host \space machine's \space terminal}$, enter:
```
cd $HOME/STM32MPU_workspace/manual/
sudo mksquashfs nfsroot/ nfsroot.sqfs -noappend
```
Option `-noappend` makes `mksquashfs` create the image from scratch rather than appending to it.

We can mount the _SquashFS_ filesystem image on our ${\color{blue}host \space machine}$ to have a look at it. Note that we have to use the absolute path to `nfsroot.sqfs`.
```
sudo mount -o loop /home/<user>/STM32MPU_workspace/manual/nfsroot.sqfs /mnt
```
Replace `<user>` by your ${\color{blue}host \space machine}$'s username. In the authors' case, we typed `sudo mount -o loop /home/tin/STM32MPU_workspace/manual/nfsroot.sqfs /mnt`

Go to _mount point_ `/mnt` to check.
```
cd /mnt
ls
```

You should see the terminal displays contents just like our original `nfsroot` directory.

Now, we un-mount the_SquashFS_ filesystem image.
```
cd
sudo umount /home/<username>/STM32MPU_workspace/manual/nfsroot.sqfs
```
Replace `<username>` by your ${\color{blue}host \space machine}$'s username.

**Shutdown your ${\color{green}target}$ by using `halt` command then power off. Plug the SD card out of your ${\color{green}target}$, then plug the SD card into your ${\color{blue}host \space machine}$**.

On your ${\color{blue}host \space machine's \space terminal}$, run this command to un-mount all partitions of SD card device `/dev/sdb`:
```
sudo umount /dev/sdb*
```

Write the `nfsroot.sqfs` _SquashFS_ image file into the 5th partition of the SD card (partition _rootfs_).
```
cd $HOME/STM32MPU_workspace/manual/
sudo dd if=nfsroot.sqfs of=/dev/sdb5 bs=1M conv=fdatasync
```

Run these commands before plugging the SD card out.
```
sudo sync
sudo umount /dev/sdb*
sudo eject /dev/sdb
```

**Plug the SD card out of your ${\color{blue}host \space machine}$, then plug the SD card into your ${\color{green}target}$**.


### Use the SquashFS partition as root filesystem

Power on your ${\color{green}target}$. However, when the U-Boot starts up, spam the combination `[Ctrl + [C]` on your ${\color{green}target's \space terminal}$ immediately to stop the kernel booting. Stop spamming `[Ctrl + [C]` when you see the prompt `STM32MP>` appears.

Recall that to make U-Boot pass the **kernel command line** (e.g., `root=` and `console=`) to the kernel, we use U-Boot environment variable `bootargs`. Our **kernel command line** to specify NFS to be our root filesystem is `root=/dev/nfs`.

We can confirm this by entering: (on your ${\color{green}target's \space terminal}$)
```
STM32MP> printenv bootargs
```

Your ${\color{green}target's \space terminal}$ should display something like:
```
bootargs=console=ttySTM0,115200 root=/dev/nfs ip=<target's IP> nfsroot=<host's IP>:/home/<user>/STM32MPU_workspace/manual/nfsroot,nfsvers=3,tcp rw
```

Drag the window of your ${\color{green}target's \space terminal}$ to lengthen it in horizontal direction like the following image.

![long target's terminal](https://github.com/user-attachments/assets/378cec6c-6910-430c-9c9e-2bf76f1dbb07)

The reason is that we will edit _U-Boot environment variable_ `bootargs`. Since the content of `bootargs` is quite long and ${\color{green}target's \space terminal}$ will tend to behave strange when it cannot displays all content on 1 line, we need to lengthen the terminal's window in horizontal direction to avoid errors.

Furthermore, we need to save our _U-Boot environment variable_ `bootargs` where we configured it to mount rootfs on NFS. This saved version `bootargsnfs` will become handy in the future when we need to use NFS again.
```
STM32MP> setenv bootargsnfs ${bootargs}
```

On your ${\color{green}target's \space terminal}$, enter:
```
STM32MP> editenv bootargs
```

Edit `bootargs` like the following and hit `[Enter]`:
```
console=ttySTM0,115200 root=/dev/mmcblk0p5 rootwait
```
* The option `rootwait` tells the kernel to wait for the SD card to be initialized before actually mounting the root filesystem because SD cards are detected asynchronously by the kernel and the kernel might mount root filesystem too early. 

Check to confirm:
```
STM32MP> printenv bootargsnfs
```

Your ${\color{green}target's \space terminal}$ should print:
```
bootargsnfs=console=ttySTM0,115200 root=/dev/nfs ip=<target's IP> nfsroot=<host's IP>:/home/<username>/STM32MPU_workspace/manual/nfsroot,nfsvers=3,tcp rw
```

Check to confirm:
```
STM32MP> printenv bootargs
```

Your ${\color{green}target's \space terminal}$ should print:
```
bootargs=console=ttySTM0,115200 root=/dev/mmcblk0p5 rootwait
```

Always remember to save:
```
STM32MP> saveenv
```

**Reset the ${\color{green}target}$ by pressing the RESET button**. Check if our Linux kernel boots.

On your ${\color{green}target's \space terminal}$, enter
```
~ # mkdir test
```

Your ${\color{green}target's \space terminal}$ should return `mkdir: can't create directory 'test': Read-only file system`.



## Put a complete system in the SD card

Recall that we use TFTP to download compressed kernel image `zImage` and ${\color{green}target}$'s Device Tree Blob (DTB) from ${\color{blue}host \space machine}$ to ${\color{green}target}$. Now we are going to put Linux kernel and DTB into the SD card and load them.


### Copy the Linux kernel and DTB to SD card

Recall [when we partitioned the SD card](https://github.com/sttinguye/esps_with_stm32mp1/wiki/%5BM2%5D-Bootloader-(TF%E2%80%90A-and-U%E2%80%90Boot)#partition-the-sd-card), we used the 4th partition (partition _bootfs_) to store _U-Boot environment variables_. So we are going to put the Linux kernel and DTB into partition _bootfs_ and load them from there.

**Shutdown your ${\color{green}target}$ by using `halt` command then powering it off. Plug the SD card out of your ${\color{green}target}$ and plug the SD card into your  ${\color{blue}host \space machine}$**

On your ${\color{blue}host \space machine's \space terminal}$, run this command to un-mount all partitions of SD card device `/dev/sdb`:
```
sudo umount /dev/sdb*
```

We are going to copy the compressed kernel image `zImage` and DTB `stm32mp157c-dk2.dtb` from `/srv/tftp` directory to the 4th partition (partition _bootfs_) of SD card.

Remember to mount the partition first.
```
sudo mount -t ext4 /dev/sdb4 /mnt/usbkey
```

Now we copy the files.
```
sudo cp /srv/tftp/zImage /srv/tftp/stm32mp157c-dk2.dtb /mnt/usbkey
```

Check the contents.
```
ls /mnt/usbkey
```
You should see the files we just copied to.

Unmount partition _bootfs_, which is the 4th partition.
```
cd
sudo umount /dev/sdb4
```

Run these commands before plugging the SD card reader out.
```
sudo sync
sudo umount /dev/sdb*
sudo eject /dev/sdb
```

**Plug the SD card out of your ${\color{blue}host \space machine}$, then plug the SD card into your ${\color{green}target}$**.


### Load Linux kernel and DTB from SD card

Power on your ${\color{green}target}$. However, when the U-Boot starts up, spam the combination `[Ctrl + [C]` on your ${\color{green}target's \space terminal}$ immediately to stop the kernel booting. Stop spamming `[Ctrl + [C]` when you see the prompt `STM32MP>` appears.

On your ${\color{green}target's \space terminal}$, enter:
```
STM32MP> ls mmc 0:4
```
You should see the _U-Boot environment variables_ file `uboot.env`, Linux kernel compressed image file `zImage`, and DTB `stm32mp157c-dk2.dtb`.

Now we will try to load kernel and DTB from our SD card.
```
STM32MP> load mmc 0:4 0xc2000000 zImage
STM32MP> load mmc 0:4 0xc4000000 stm32mp157c-dk2.dtb
STM32MP> bootz 0xc2000000 - 0xc4000000
```
Your kernel should be booted as normal.

We are now ready to boot our ${\color{green}target}$ entirely from SD card.

**Press RESET button of the ${\color{green}target}$. When the U-Boot starts up, spam the combination `[Ctrl + [C]` on your ${\color{green}target's \space terminal}$ immediately to stop the kernel booting. Stop spamming `[Ctrl + [C]` when you see the prompt `STM32MP>` appears.**

However, we need to save our `bootcmd` where we configured it to download files via TFTP because it may become handy in the future.
```
STM32MP> setenv bootcmdtftp ${bootcmd}
```

Now we modify our `bootcmd` _U-Boot environment variable_ to make it boot everything from SD card.
```
STM32MP> editenv bootcmd
```

Modify it to be like the following.
```
load mmc 0:4 0xc2000000 zImage; load mmc 0:4 0xc4000000 stm32mp157c-dk2.dtb; bootz 0xc2000000 - 0xc4000000
```

Check:
```
STM32MP> printenv bootcmdtftp
STM32MP> printenv bootcmd
```

Finally, save it:
```
STM32MP> saveenv
```

Check one last time and we are finished!