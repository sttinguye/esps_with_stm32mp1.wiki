```
cd $HOME/esps_ws/kernel
```

```
git clone https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux
cd linux
git remote add stable https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux
git fetch stable
```

```
git branch -a
```

```
make kernelversion
```

```
git checkout stable/linux-6.1.y
```

```
make kernelversion
```

```
export PATH=$HOME/x-tools/arm-homemade-linux-musleabihf/bin:$PATH
```

```
export ARCH=arm
export CROSS_COMPILE=arm-linux-
```

```
make help
```

```
make menuconfig
```

Enter `General architecture-dependent options`
* disable `GCC plugins`

Exit to main menu

Enter `System Type` submenu
* disable all SoC support options, except the STM32MP157 options. Note that the TI options are hidden in its `TI OMAP/AM/DM/DRA Family` submenu.

Exit to main menu

Enter `Device Driver` submenu
* Enter `GPIO Support` submenu, enable `/sys/class/gpio/... (sysfs interface)`

Save everything by locating to the `Save` option in the bottom of menuconfig.

```
#
# using defaults found in arch/arm/configs/multi_v7_defconfig
#


*** End of the configuration.
*** Execute 'make' to start the build or try 'make help'.
```

```
make -j8
```

`arch/arm/boot/zImage`
`arch/arm/boot/dts/stm32mp157c-dk2.dtb`

```
sudo cp arch/arm/boot/zImage /srv/tftp/
sudo cp arch/arm/boot/dts/stm32mp157c-dk2.dtb /srv/tftp/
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
saveenv
```