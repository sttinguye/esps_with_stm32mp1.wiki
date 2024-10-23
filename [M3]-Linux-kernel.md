This page shows how to get Linux kernel from official Linux sources from the official kernel sources and compile our Linux kernel.

There are 2 official kernel sources:
* The mainline versions maintained by Linus Torvalds: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git
* The stable versions maintained by Greg Kroah-Hartman, Sasha Levin, and the community: https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git

Additionally, chip vendors also have their own version of Linux kernel for their products. For example, ST has a Linux kernel for our STM32MP15C-DK2 board at [STM32MP15 Linux kernel overview](https://wiki.st.com/stm32mpu/wiki/STM32MP15_Linux_kernel_overview).



## Contents

1. **Setup**

2. **Get Linux kernel sources** \
   2.1. Get the mainline Linux kernel versions \
   2.2. Get the stable Linux kernel versions \
   2.3. Choose a stable Linux kernel version

3. **Configure Linux kernel**

4. **Tips regarding menuconfig**

5. **Compile Linux kernel**

6. **Boot the Linux kernel**



## Setup

On ${\color{blue}host \space machine}$, go to `$HOME/STM32MPU_workspace/manual` directory
```
cd $HOME/STM32MPU_workspace/manual
```

Create directory `kernel`.
```
mkdir kernel
```

Locate to directory `kernel`.
```
cd kernel
```



## Get Linux kernel sources


### Get the mainline Linux versions

On ${\color{blue}host \space machine's \space terminal}$, enter:
```
git clone https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux
```

This will take some time depending on your internet connection.

Locate to directory `linux`.
```
cd linux
```


### Get the stable Linux kernel versions

We need to obtain the stable versions of the Linux kernel.

On ${\color{blue}host \space machine's \space terminal}$, enter:
```
git remote add stable https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux
git fetch stable
```

Check the branches:
```
git branch -a
```

Press `q` key to quit.


### Choose a stable Linux kernel version

According to [Active Kernel Releases](https://www.kernel.org/category/releases.html), kernel version `6.6` is the latest and receive LTS. So we will choose this one.

First, on your ${\color{blue}host \space machine's \space terminal}$, locate to directory `$HOME/STM32MPU_workspace/manual/kernel/linux/`.
```
cd $HOME/STM32MPU_workspace/manual/kernel/linux/
```

On your ${\color{blue}host \space machine's \space terminal}$, enter this command to know which branch of kernel version we are using:
```
make kernelversion
```

The authors' ${\color{blue}host \space machine's \space terminal}$ returns `6.12.0-rc3`. Your ${\color{blue}host \space machine's \space terminal}$ will return **differently**.

The point here is that we are not on the branch kernel version `6.6.x`. We need to switch to it.

On your ${\color{blue}host \space machine's \space terminal}$, execute this command to list all branches:
```
git branch -a
```

Press `[arrow-down]` key on your keyboard to find a branch that has a name something like `6.6`.

You will find the branch `remotes/stable/linux-6.6.y`. This is the branch we need to switch to.

Press `[q]` key on your keyboard to exit.

On your ${\color{blue}host \space machine's \space terminal}$, execute this command to switch to branch `remotes/stable/linux-6.6.y`.
```
git checkout stable/linux-6.6.y
```

Check again, make sure your ${\color{blue}host \space machine's \space terminal}$ returns `6.6.x`.
```
make kernelversion
```



## Configure Linux kernel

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

Similarly to U-Boot, we also have some default configuration files for certain boards. So we will find the one suit best for our ${\color{green}target}$.

The [Linux Kernel Documentation for STM32 ARM](https://docs.kernel.org/arch/arm/stm32/overview.html) recommends `multi_v7_defconfig` configuration.

On your ${\color{blue}host \space machine's \space terminal}$, enter:
```
make help | grep multi_v7_defconfig
```

Your ${\color{blue}host \space machine's \space terminal}$ should return `multi_v7_defconfig          - Build for multi_v7`.

So we apply this `multi_v7_defconfig` configuration:
```
make multi_v7_defconfig
```

However, as the name suggests, `multi_v7_defconfig` is a big kernel and supports multiple boards. So we need to further configure this to shrink it down to support our ${\color{green}target}$ only.
```
make menuconfig
```

The _menuconfig_ will be displayed like the following image.

![image](https://github.com/user-attachments/assets/bffc5abe-73df-4c39-a51c-d00d08f34ee2)

Now we will go to into some submenus to configure our kernel.

In `General architecture-dependent options` submenu:
* ${\color{red}disable}$ `GCC plugins` option if it is set. This will skip building additional gcc plugins, which we do not need right now.

  The following image shows an example.

  ![disable GCC plugin](https://github.com/user-attachments/assets/f428435f-d68e-4b9f-85ff-6ca5a853431b)

Exit to the _menuconfig_.

In `System Type` submenu:
* ${\color{red}disable}$ all SoC support options, except the `STMicroelectronics STM32MP157` options.
* Remember to ${\color{red}disable}$ all TI options hidden in the `TI OMAP/AM/DM/DRA Family` submenu too.

  The following images shows example outputs.

  ![disable SoC-1](https://github.com/user-attachments/assets/c11693fd-8f75-44d6-a7ac-9a09d521f4c5)

  ![disable hidden TI](https://github.com/user-attachments/assets/662f3208-f37e-4137-9424-50b7ae221b1d)

  ![only leave STM32MP15](https://github.com/user-attachments/assets/55c0b2b4-36a9-4fc0-bd45-459985fff4f5)

  ![disable the rest](https://github.com/user-attachments/assets/56d478fc-328c-4781-96cb-2541108a2ec7)

Exit to the _menuconfig_.

Go to `Device Driver` submenu:
* Enter `Graphics support` submenu:
  * ${\color{red}disable}$ `Direct Rendering Manager` because we do not need any thing related to graphics right now.

Save our configuration, it will display to confirm if you want to save into `.config` file. Choose OK.

Exit.



## Tips regarding menuconfig

> [!TIP]
> You can tweak it more by running `make menuconfig` again. However, your configurations will not be saved by Git because you overwrite to `.config` file. So you need to run these commands.
> ```
> make savedefconfig
> mv defconfig arch/arm/configs/my_cool_defconfig
> ```

> [!TIP]
> If your `.config` file is from a previous kernel version, type `make oldconfig` to update it. Also, if you edit `.config` file by hand, run `make oldconfig` is a good practice.

> [!TIP]
> If you want to undo your configuration, you can type `cp .config.old .config` to go back to the previous configuration.



## Compile Linux kernel

On your ${\color{blue}host \space machine's \space terminal}$, enter:
```
make -j8
```

Important compilation files
* `$HOME/STM32MPU_workspace/manual/kernel/linux/arch/arm/boot/zImage`: compressed kernel image for ARM.
* `$HOME/STM32MPU_workspace/manual/kernel/linux/arch/arm/boot/dts/st/stm32mp157c-dk2.dtb`: compiled Device Tree Blob.



## Boot the Linux kernel

A typical boot process using U-Boot is as follow:
1. U-Boot load the compressed kernel image file `zImage` at address X in memory.
2. U-Boot load the compiled Device Tree Blob `stm32mp157c-dk2.dtb` at address Y in memory.
3. U-Boot start the kernel by the command `bootz X - Y`. The `-` means that we do not use `initramfs`.

In addition to the `.config` file we configure for the kernel, we can change some important behaviors of the kernel using the **kernel command line**.

For example, `root=` determines the root filesystem, and `console=` determines where the kernel messages are printed on.

To make U-Boot pass the **kernel command line** (e.g., `root=` and `console=`) to the kernel, we use `bootargs` _U-Boot environment variable_. So we use the typical syntax `setenv` to set the `bootargs` environment variable: `setenv bootargs console=...`.

Startup the ${\color{green}target}$ as described in [Target startup sequence](https://github.com/sttinguye/esps_with_stm32mp1/wiki/%5BM2%5D-Bootloader-(TF%E2%80%90A-and-U%E2%80%90Boot)#target-startup-sequence) to obtain a ${\color{green}target's \space terminal}$.

On your ${\color{green}target's \space terminal}$, enter:
```
STM32MP> setenv bootargs console=ttySTM0,115200
STM32MP> saveenv
```

The above command is a **kernel command line** telling the kernel to print kernel messages on the serial communication, which is our ${\color{green}target's \space terminal}$.

Next, we use the TFTP we set up in [the previous section](https://github.com/sttinguye/esps_with_stm32mp1/wiki/%5BM2%5D-Bootloader-(TF%E2%80%90A-and-U%E2%80%90Boot)#set-up-trivial-file-transfer-protocol-protocol-tftp-to-download-files-from-host-machine-to-target) to download the compressed kernel image file `zImage` and the compiled Device Tre Blob `stm32mp157c-dk2.dtb` to our ${\color{green}target}$.

On your ${\color{blue}host \space machine's \space terminal}$, enter this command to copy `zImage` to directory `/srv/tftp/`:
```
sudo cp $HOME/STM32MPU_workspace/manual/kernel/linux/arch/arm/boot/zImage /srv/tftp/
```

On your ${\color{blue}host \space machine's \space terminal}$, enter this command to copy `stm32mp157c-dk2.dtb` to directory `/srv/tftp/`:
```
sudo cp $HOME/STM32MPU_workspace/manual/kernel/linux/arch/arm/boot/dts/st/stm32mp157c-dk2.dtb /srv/tftp/
```

On your ${\color{blue}host \space machine's \space terminal}$, list the content of directory `/srv/tftp/` to check the files:
```
ls /srv/tftp/
```

Your ${\color{blue}host \space machine's \space terminal}$ should return `HelloWorld.txt  stm32mp157c-dk2.dtb  zImage`.

On your ${\color{green}target's \space terminal}$, enter this command to download `zImage` from directory `/srv/tftp/` into the RAM of our ${\color{green}target}$ at address `0xc2000000`:
```
STM32MP> tftp 0xc2000000 zImage
```

On your ${\color{green}target's \space terminal}$, enter this command to download `stm32mp157c-dk2.dtb` from directory `/srv/tftp/` into the RAM of our ${\color{green}target}$ at address `0xc4000000`:
```
STM32MP> tftp 0xc4000000 stm32mp157c-dk2.dtb
```

Now boot the kernel:
```
STM32MP> bootz 0xc2000000 - 0xc4000000
```

Your ${\color{green}target's \space terminal}$ should print the booting messages and end up panicking `[    2.658979] ---[ end Kernel panic - not syncing: VFS: Unable to mount root fs on unknown-block(0,0) ]---` because we have not set up a root filesystem yet.

Now, press RESET button on your ${\color{green}target}$.

Finally, we need to automate the loading steps by entering this command on your ${\color{green}target's \space terminal}$.
```
STM32MP> setenv bootcmd 'tftp 0xc2000000 zImage; tftp 0xc4000000 stm32mp157c-dk2.dtb; bootz 0xc2000000 - 0xc4000000'
STM32MP> saveenv
```

Press RESET button on your ${\color{green}target}$ to check if everything is automated.