As mentioned from the previous page about Linux kernel, we need to mount a _rootfs_ by passing a variable into the **kernel command line** `root=...` or else the kernel will panic. This page will show you to setup a rootfs mounted from the net work using NFS (Network File System) protocol.

There are many methods the _rootfs_ can be mounted:
* from partitions of storage devices (e.g., SD card, flash, USB stick, etc.).
* _initramfs_.
* NFS (Network File System) protocol.

Due to the fact that plugging the SD card out of ${\color{green}target}$, plugging it into the ${\color{blue}host \space machine}$, flashing it, and plugging it back to the ${\color{green}target}$ are no fun and very prone to errors, we will temporarily use NFS protocol to mount our _rootfs_ and add components to our _rootfs_. After we test our_rootfs_, we will create a partition of our SD card and put our _rootfs_ into it and then boot the ${\color{green}target}$ entirely from SD card. For now, we setup and use NFS in this page.

The following diagram illustrates how NFS works.

![NFS protocol](https://github.com/user-attachments/assets/3e068e9e-9939-4026-9d3a-f573cbbd2055)



## Contents

1. **Setup NFS server**

2. **Configure kernel to allow NFS**

3. **Boot the kernel with our NFS**



## Set up NFS server

On ${\color{blue}host \space machine}$, go to `$HOME/STM32MPU_workspace/manual` directory
```
cd $HOME/STM32MPU_workspace/manual
```

Create directory `nfsroot`.
```
mkdir nfsroot
```

Locate to directory `nfsroot`.
```
cd nfsroot
```

On your ${\color{blue}host \space machine's \space terminal}$, install NFS server.
```
sudo apt install nfs-kernel-server
```

Edit the file `/etc/exports` to connect the NFS server, which is our ${\color{blue}host \space machine}$, to the NFS client, which is our ${\color{green}target}$.
```
sudo nano /etc/exports
```

Drag your terminal to lengthen it in the horizontal direction to edit easily.

> [!IMPORTANT]
> Recall in [the previous section about obtaining local IP address for host machine and target](https://github.com/sttinguye/esps_with_stm32mp1/wiki/%5BM2%5D-Bootloader-(TF%E2%80%90A-and-U%E2%80%90Boot)#obtain-local-ip-addresses):
> * the authors' ${\color{blue}host \space machine}$ has local IP address `192.168.0.102`.
> * the authors' ${\color{green}target}$ has local IP address `192.168.0.103`.
> 
> The local IP addresses of your ${\color{blue}host \space machine}$ and ${\color{green}target}$ will be **different**.
>
> For simplicity, we will use these IP addresses. Please, make the change accordingly.

> [!IMPORTANT]
> When you see the path `/home/tin/...`, remember not copy it 100% because your ${\color{blue}host \space machine}$'s username will likely not `tin` like us. For example, if your ${\color{blue}host \space machine}$'s username is `bob`, you need to modify the path to be `/home/bob/...`.

Copy and paste this line into your `/etc/exports` file.
```
/home/<username>/STM32MPU_workspace/manual/nfsroot <target's IP address>(rw,no_root_squash,no_subtree_check)
```

To save and exit, press the keyboard combination `[Ctrl] + [x]`. Terminal will ask yer or no, type "y" and press `[Enter]`.

So for the authors' case, we will enter `/home/tin/STM32MPU_workspace/manual/nfsroot 192.168.0.103(rw,no_root_squash,no_subtree_check)`.

The following image shows an example.

![edit /etc/exports file](https://github.com/user-attachments/assets/3906b765-a116-4511-86c0-6b66db569090)

On your ${\color{blue}host \space machine's \space terminal}$, run this command to reload the file `/etc/exports` to reset the NFS server.
```
sudo exportfs -r
```



## Configure kernel to allow NFS

We need to go to our kernel's configuration to check if our kernel allow NFS. Your kernel's configuration may have already allowed it by default but it is a good practice to double-check things.

On your ${\color{blue}host \space machine's \space terminal}$, locate to directory `$HOME/STM32MPU_workspace/manual/kernel/linux/`, where we store our kernel.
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

On your ${\color{blue}host \space machine's \space terminal}$, run this to open _menuconfig_:
```
make menuconfig
```

In `File systems` submenu:
* ensure that `Network File Systems` option is ${\color{green}enabled}$.

This means that the kernel already has NFS client for our ${\color{green}target}$.

The following image shows an example.

![image](https://github.com/user-attachments/assets/e06e14fd-8a08-4239-8756-c3c61c19ffdc)

Exit to _menuconfig_.

In `Device Drivers` submenu:
* In `Generic Driver Options` submenu:
  * ensure that `Automount devtmpfs at /dev, after the kernel mounted the rootfs` is ${\color{green}enabled}$.

In the next section, you will understand why we need to also mount _devtmpfs_ filesystem in directory `/dev/` of our root filesystem.

The following image shows an example.

![enable to automount devtmpfs](https://github.com/user-attachments/assets/56522de1-c996-464f-b23b-b9ab0683dd22)

**In the authors' case, we did not have to do any changes to _menuconfig_ because the required configurations are already set by default. **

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

## Boot the kernel with our rootfs

Recall that we have automated the booting steps by setting the _U-Boot environment variable_ `bootcmd` in [previous section](https://github.com/sttinguye/esps_with_stm32mp1/wiki/%5BM3%5D-Linux-kernel#boot-the-linux-kernel). However, we have not specified the **kernel command line** `root=`. Hence, your ${\color{green}target's \space terminal}$ will stuck panicking `[    2.658979] ---[ end Kernel panic - not syncing: VFS: Unable to mount root fs on unknown-block(0,0) ]---`.

Now we will boot the kernel again but this time we specify the **kernel command line** `root=...` to use our NFS root filesystem in directory `/home/tin/STM32MPU_workspace/manual/nfsroot`.

Startup the ${\color{green}target}$ as described in [Target startup sequence](https://github.com/sttinguye/esps_with_stm32mp1/wiki/%5BM2%5D-Bootloader-(TF%E2%80%90A-and-U%E2%80%90Boot)#target-startup-sequence) to obtain a ${\color{green}target's \space terminal}$.

When the ${\color{green}target}$ is booting, spam the combination `[Ctrl + [C]` immediately to stop the kernel booting. Stop spamming `[Ctrl + [C]` when you see the prompt `STM32MP>` appears.

> [!IMPORTANT]
> Recall in [the previous section about obtaining local IP address for host machine and target](https://github.com/sttinguye/esps_with_stm32mp1/wiki/%5BM2%5D-Bootloader-(TF%E2%80%90A-and-U%E2%80%90Boot)#obtain-local-ip-addresses):
> * the authors' ${\color{blue}host \space machine}$ has local IP address `192.168.0.102`.
> * the authors' ${\color{green}target}$ has local IP address `192.168.0.103`.
> 
> The local IP addresses of your ${\color{blue}host \space machine}$ and ${\color{green}target}$ will be **different**.
>
> For simplicity, we will use these IP addresses. Please, make the change accordingly.

> [!IMPORTANT]
> When you see the path `/home/tin/...`, remember not copy it 100% because your ${\color{blue}host \space machine}$'s username will likely not `tin` like us. For example, if your ${\color{blue}host \space machine}$'s username is `bob`, you need to modify the path to be `/home/bob/...`.

Recall that to make U-Boot pass the **kernel command line** (e.g., `root=` and `console=`) to the kernel, we use _U-Boot environment variable_ `bootargs`.

On your ${\color{green}target's \space terminal}$, add 1 line to our _U-Boot environment variable_ `bootargs`:
```
STM32MP> setenv bootargs ${bootargs} root=/dev/nfs ip=<target's IP address> nfsroot=<host's IP address>:/home/<user>/STM32MPU_workspace/manual/nfsroot,nfsvers=3,tcp rw
```

To avoid errors when copying long command, please lengthen your ${\color{green}target's \space terminal}$ in horizontal direction then copy the long command like the following image.

![long command in long terminal](https://github.com/user-attachments/assets/303ec273-b422-45d5-b99e-7f41a6abd1a2)

So for the authors' case, we will enter `STM32MP> setenv bootargs ${bootargs} root=/dev/nfs ip=192.168.0.103 nfsroot=192.168.0.102:/home/tin/STM32MPU_workspace/manual/nfsroot,nfsvers=3,tcp rw`.

Always remember to save the _U-Boot environment variables_.
```
STM32MP> saveenv
```

You will wonder what is `/dev/nfs` in **kernel command line** `root=/dev/nfs`. Basically, _block storage devices_ are represented as files in directory `/dev/`. So NFS is `/dev/nfs`.

Now, press the RESET button of the ${\color{green}target}$.

Our kernel is now able to be booted and does not panic because of `Unable to mount root fs` anymore. The ${\color{green}target's \space terminal}$ will print `VFS: Mounted root (nfs filesystem) on device 0:15`.

However, the kernel also gives the error `devtmpfs: error mounting -2`. The following image shows an example.

![devtmpfs error mounting](https://github.com/user-attachments/assets/067aefa9-fd65-4a27-ac04-408fab1b7c8f)

This error means that our kernel tried to mount the _devtmpfs_ filesystem in directory `/dev/` in root filesystem. Directory `/dev/` in root filesystem is the directory `dev/` under directory `/$HOME/STM32MPU_workspace/manual/nfsroot/`. We have not created any directory under `/$HOME/STM32MPU_workspace/manual/nfsroot/` directory yet.

_devtmpfs_ filesystem is an essential element of Linux, it includes things like `/dev/tty#` and `/dev/ttyS#`. _devtmpfs_ indicates devices as they are connected.

In order to fix this problem, we created a `dev/` directory under `/$HOME/STM32MPU_workspace/manual/nfsroot/` directory. On your ${\color{blue}host \space machine's \space terminal}$, enter:
```
mkdir /$HOME/STM32MPU_workspace/manual/nfsroot/dev/
```

Press the RESET button of the ${\color{green}target}$.

Now, you should see the message `devtmpfs: mounted`.

However the kernel still panic because of `Kernel panic - not syncing: No working init found.  Try passing init= option to kernel. See Linux Documentation/admin-guide/init.rst for guidance.`.

To explain this error, we need to know that Linux needs 3 components to work:
* an `init` _application_, which starts all user applications and services.
* a Shell for user to enter commands.
* Basic _UNIX executables_ such as `cp`, `mv`, `mkdir`, etc.

Based on the error message, we lack the `init` _application_, which will be discussed in our next page about _BusyBox_.