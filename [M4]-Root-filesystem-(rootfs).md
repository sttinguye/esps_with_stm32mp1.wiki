As mentioned from the previous page about Linux kernel, we need to mount a _rootfs_ by passing a variable into the **kernel command line** `root=...` or else the kernel will panic. This page will show you to setup a rootfs mounted from the net work using NFS (Network File System) protocol.

There are many methods the _rootfs_ can be mounted:
* from partitions of storage devices (e.g., SD card, flash, USB stick, etc.).
* _initramfs_.
* NFS (Network File System) protocol.

Due to the fact that plugging out SD card, plugging it into the ${\color{blue}host \space machine}$, flashing it again, and plugging it back to the ${\color{green}target}$ are no fun and very prone to errors, we will temporarily use NFS protocol to mount our _rootfs_. We will change this in the following pages.

The following diagram illustrates how NFS work.

![NFS protocol](https://github.com/user-attachments/assets/3e068e9e-9939-4026-9d3a-f573cbbd2055)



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

So for the authors' case, we will enter `/home/tin/STM32MPU_workspace/manual/nfsroot 192.168.0.103(rw,no_root_squash,no_subtree_check)`.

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

Remember that we built our cross-compiling toolchain in directory `$HOME/x-tools`. So the cross compiling tool binaries are in directory `$HOME/x-tools/arm-esps-linux-musleabihf/bin`.

Therefore, before doing anything, we need to add the binaries to our `$PATH` to use the toolchain easily.
```
export PATH=$HOME/x-tools/arm-esps-linux-musleabihf/bin:$PATH
```

Specify the cross-compiler prefix to the toolchain we built earlier, which is the tuple part before "gcc" in our cross-compiling executable name `arm-linux-gcc` in directory `$HOME/x-tools/arm-esps-linux-musleabihf/bin`.
```
export CROSS_COMPILE=arm-linux-
```

Additionally, we need to specify which architecture the kernel will build for:
```
export ARCH=arm
```

On your ${\color{blue}host \space machine's \space terminal}$, run this to open _menuconfig_:
```
make menuconfig
```

In `File systems` submenu:
* ensure that `Network File Systems` option is ${\color{green}enabled}$.

The following image shows an example.

XXXXXXXXXXXXX

Exit to _menuconfig_.

In `Device Drivers` submenu:
* In `Generic Driver Options` submenu:
  * ensure that `Automount devtmpfs at /dev, after the kernel mounted the rootfs` is ${\color{green}enabled}$.

In the next section, you will understand why we need to also mount _devtmpfs_ filesystem in directory `/dev/` of our root filesystem.

The following image shows an example.

XXXXXXXXXXXXX

> [!NOTE]
> In the authors' case, we did not have to change anything because the required configurations are set by default. 
>
> However, if you make any changes, save and exit _menuconfig_. Additionally, you can save your configs to add it to Git (Git will not track `.config` file) by following [this guide](https://github.com/sttinguye/esps_with_stm32mp1/wiki/%5BM3%5D-Linux-kernel#tips-regarding-menuconfig).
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

Open another ${\color{blue}host \space machine's \space terminal}$ session, run this command to set serial communication to the ${\color{green}target}$:
```
picocom -b 115200 /dev/ttyACM0
```

Power on the ${\color{green}target}$ and we obtain a ${\color{green}target's \space terminal}$.

When the ${\color{green}target}$ is booting, spam the combination `[Ctrl + [C]` immediately to stop the kernel booting until you see the prompt `STM32MP>`.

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

So for the authors' case, we will enter `STM32MP> setenv bootargs ${bootargs} root=/dev/nfs ip=192.168.0.103 nfsroot=192.168.0.102:/home/tin/STM32MPU_workspace/manual/nfsroot,nfsvers=3,tcp rw`.

Always remember to save the _U-Boot environment variables_.
```
STM32MP> saveenv
```

You will wonder what is `/dev/nfs` in **kernel command line** `root=/dev/nfs`. Basically, _block storage devices_ are represented as files in directory `/dev/`. So NFS is `/dev/nfs`.

