So far, we have been using TFTP protocol to download Linux kernel to our ${\color{green}target}$ to boot it and then we use NFS as our root filesystem. We have used network-related protocols to ease the development phase and avoid plugging the SD card in and out. Now, we need a complete system in SD card. So this is what we are going to do in this page.



## Setup

First we make sure that _SquashFS_ and _ext4_ are enabled in our Linux kernel.

There are generally 2 ways to check: check from ${\color{green}target}$, and check from ${\color{blue}host \space machine}$.

1. Checking from ${\color{green}target}$ is straightforward:
```
~ # cat /proc/filesystem
```

Find `squashfs` and `ext4` in the texts the terminal returns. You can also use `cat /proc/filesystem | grep squashfs` to find faster.

2. Checking from ${\color{blue}host \space machine}$ requires more steps.

On your ${\color{blue}host \space machine}$, locate to directory `$HOME/STM32MPU_workspace/manual/kernel/linux/`, which we store our kernel:
```
cd $HOME/STM32MPU_workspace/manual/kernel/linux/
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
3. Additionally, we need to specify which architecture to build for:
```
export ARCH=arm
```

On your ${\color{blue}host \space machine's \space terminal}$, you can check if _SquashFS_ is enabled by:
```
cat .config | grep SQUASHFS
```

On your ${\color{blue}host \space machine's \space terminal}$, you can check if _ext4_ is enabled by:
```
cat .config | grep EXT4
```

Otherwise, we can go the old way we usually do, go to _menuconfig_.
```
make menuconfig
```

In `File systems` submenu:
* Confirm that `The Extended 4 (ext4) filesystem` is ${\color{green}enabled}$.
* Under `Miscellaneous filesystems`:
  * Confirm that `SquashFS 4.0 - Squashed file system support` is ${\color{green}enabled}$.

In the authors' case, we did not have to change anything because _SquashFS_ and _ext4_ support are enabled by default.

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
> Finally, check the command `cat /proc/filesystem` on your ${\color{green}target}$.



## Add partitions to our SD card

Recall in [previous section where we partition our SD card for the first time](https://github.com/sttinguye/esps_with_stm32mp1/wiki/%5BM2%5D-Bootloader-(TF%E2%80%90A-and-U%E2%80%90Boot)#partition-the-sd-card), we partition our SD card into 4 partitions: fsbl1, fsbl2, fip, and bootfs.

Plug the SD card out of your ${\color{green}target}$ and plug it into your ${\color{blue}host \space machine}$.

Recall that the authors' ${\color{blue}host \space machine}$ does not have SD card slot, so we used SD card reader. Hence our SD device shown on Ubuntu 22.04 is `/dev/sdb`. If your ${\color{blue}host \space machine}$ has a SD card slot, then your SD device shown on Ubuntu 22.04 will **likely** be `/dev/mmcblk0`.

On your ${\color{blue}host \space machine's \space terminal}$, run this command to un-mount all partitions:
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

Quit `parted` program:
```
(parted) print
```

Next, on your ${\color{blue}host \space machine's \space terminal}$, create an empty _ext4_ filesystem on the sixth partition of the SD card:
```
sudo mkfs.ext4 -L data -E nodiscard /dev/sdb6
```
* option `-L data` sets the label `data` for the filesystem.
* option `-E nodiscard` tells `mkfs.ext4` to **not** attempt to discard blocks at _mkfs_ time. 

```
sudo mkdir /mnt
sudo mkdir /mnt/usbkey/
sudo mount -t ext4 /dev/sdb6 /mnt/usbkey
ls /mnt/usbkey/
```

```
cd /mnt/usbkey
sudo nano textfile.txt
```

```
hello world!
```


```
sudo sync
sudo umount /dev/sdb*
sudo eject /dev/sdb
```

```
~# cat /proc/partitions
```

```
sudo apt install squashfs-tools
```

```
cd $HOME/esps_ws/tinysystem/
```

```
sudo mksquashfs nfsroot nfsroot.sqfs
```

```
sudo umount /dev/sdb*
```

```
sudo dd if=nfsroot.sqfs of=/dev/sdb5 bs=1M conv=fdatasync
```

```
sudo sync
sudo umount /dev/sdb*
sudo eject /dev/sdb
```

```
sudo mount -t ext4 /dev/sdb6 /mnt/usbkey
ls /mnt/usbkey/
```

```
```

```
```

```
```

```
```

```
```

```
```

```
```

```
```