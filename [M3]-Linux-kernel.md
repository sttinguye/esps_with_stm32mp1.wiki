This page shows how to get linux kernel source from official Linux source tree, then from the stable Linux releases, and compile it for our ${\color{green}target}$.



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



## Clone the official Linux source tree

On ${\color{blue}host \space machine's \space terminal}$, enter:
```
git clone https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux
```

This will take some time depending on your internet connection.

Locate to directory `linux`.
```
cd linux
```



## Add stable releases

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



## 





# Kernel - Cross-compiling


## Setup


```
cd $HOME/embedded-linux-labs/kernel
```


## Choose a particular stable version o Linux

`linux-6.6.x`


```
cd linux
```

`remotes/stable/linux-6.6.y`


```
git branch -a
```


```
make kernelversion
```

```
git checkout stable/linux-6.6.y
```


```
make kernelversion
```


## Cross-compiling environment setup


```
export PATH=$HOME/x-tools/arm-training-linux-musleabihf/bin:$PATH
```


```
export ARCH=arm
export CROSS_COMPILE=arm-linux-
```


## Linux kernel configuration


```
make help
```

`multi_v7_defconfig`


```
make menuconfig
```

The menuconfig will be displayed like the following image.

![kernel menuconfig](https://github.com/sttinguye/STM32MP1_bootlin_homework_solution/assets/131980841/8374a23e-7afe-4919-80ca-41cb99cff764)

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