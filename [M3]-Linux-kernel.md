This page shows how to get Linux kernel from official Linux sources from the official kernel sources and compile our Linux kernel.

There are 2 official kernel sources:
* The mainline versions maintained by Linus Torvalds: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git
* The stable versions maintained by Greg Kroah-Hartman, Sasha Levin, and the community: https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git

Additionally, chip vendors also have their own version of Linux kernel for their products. For example, ST has a Linux kernel for our STM32MP15C-DK2 board at [STM32MP15 Linux kernel overview](https://wiki.st.com/stm32mpu/wiki/STM32MP15_Linux_kernel_overview).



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



## Clone the mainline Linux source tree

On ${\color{blue}host \space machine's \space terminal}$, enter:
```
git clone https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux
```

This will take some time depending on your internet connection.

Locate to directory `linux`.
```
cd linux
```



## Add access stable Linux kernel releases repository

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



## Choose a stable Linux kernel version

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

Similarly to U-Boot, we also have some default configuration files for certain boards. So we will find the one suit best for our ${\color{green}target}$.

The [Linux Kernel Documentation for STM32 ARM](https://docs.kernel.org/arch/arm/stm32/overview.html) recommends `multi_v7_defconfig` configuration.

On your ${\color{blue}host \space machine's \space terminal}$, enter:
```
make help | grep multi_v7_defconfig
```

Your ${\color{blue}host \space machine's \space terminal}$ should return ``.

So we apply this `multi_v7_defconfig` configuration:
```
make multi_v7_defconfig
```

However, as the name suggests, `multi_v7_defconfig` is a big kernel and supports multiple boards. So we need to further configure this to shrink it down to support our ${\color{green}target}$ only.
```
make menuconfig
```

The menuconfig will be displayed like the following image.



Now we will go to into some submenus to configure our kernel.

In `General architecture-dependent options` submenu:
* ${\color{red}disable}$ `GCC plugins` if it is set. This will skip building special gcc plugins, which would requireextra dependencies for the build.

Exit to the main menu.

In `System Type` submenu:

* ${\color{red}disable}$ all SoC support options, except the `STMicroelectronics STM32MP157` options.
* ${\color{red}disable}$ all TI options hidden in the `TI OMAP/AM/DM/DRA Family` submenu.

![image](https://github.com/sttinguye/STM32MP1_bootlin_homework_solution/assets/131980841/00fafe19-744d-4764-8597-7f7b84703385)

![image](https://github.com/sttinguye/STM32MP1_bootlin_homework_solution/assets/131980841/3a671b58-15d7-40a7-9a9d-38eb11447128)

![image](https://github.com/sttinguye/STM32MP1_bootlin_homework_solution/assets/131980841/c45d2a6a-e8a8-4260-a6f0-fc6ee52694b7)

Exit to the main menu.

Go to `Device Driver` submenu -> `Graphics support` submenu:
* ${\color{red}disable}$ `Direct Rendering Manager`.

Save it, it will display to confirm if you want to save into `.config` file. Choose OK.


## Cross-compiling


```
make -j8
```


* `$HOME/embedded-linux-labs/kernel/linux/arch/arm/boot/zImage`
* `$HOME/embedded-linux-labs/kernel/linux/arch/arm/boot/dts/st/stm32mp157c-dk2.dtb`


## Load and boot the kernel using U-Boot


```
sudo cp $HOME/embedded-linux-labs/kernel/linux/arch/arm/boot/zImage /srv/tftp/
```


```
sudo cp $HOME/embedded-linux-labs/kernel/linux/arch/arm/boot/dts/st/stm32mp157c-dk2.dtb /srv/tftp/
```


```
ls -l /srv/tftp/
```


```
STM32MP> setenv bootargs console=ttySTM0,115200
STM32MP> saveenv
```


```
STM32MP> tftp 0xc2000000 zImage
```


```
STM32MP> tftp 0xc4000000 stm32mp157c-dk2.dtb
```


```
STM32MP> bootz 0xc2000000 - 0xc4000000
```


```
STM32MP> setenv bootcmd 'tftp 0xc2000000 zImage; tftp 0xc4000000 stm32mp157c-dk2.dtb; bootz 0xc2000000 - 0xc4000000'
```


```
STM32MP> saveenv
```