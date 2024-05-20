# Introduction

we use the **STM32MP157C-DK2 Discovery kit**, which is based on the **STM32MP157 microprocessor**.

The **STM32MP157 microprocessor** has:
* Cortex A7 dual-core @650MHz
* Vivante GPU
* Cortex M4 coprocessor @209 MHz

To learn more about the **STM32MP157 microprocessor** and find documents about it, please refer to [STM32MP15 microprocessor wiki](https://wiki.st.com/stm32mpu/wiki/STM32MP15_microprocessor).

To learn more about the **STM32MP157C-DK2 Discovery kits** and find documents about it, please refer to [STM32MP15 Discovery kits wiki](https://wiki.st.com/stm32mpu/wiki/Category:STM32MP15_Discovery_kits).

# Hardware checklist

<ins>Must-have</ins>:
- [ ] STM32MP157C-DK2 Discovery kit
- [ ] MicroSD card with **at least** 8Gb of memory
- [ ] Micro USB Type-B to USB Type-A cable
- [ ] 5V-3A power supply
- [ ] A computer/laptop running Ubuntu 20.04 or 22.04

> [!NOTE]
> we use the **STM32MP157C-DK2 Discovery kit** and a computer running **Ubuntu 22.04** so this document will refer to those devices only. Change commands/codes accordingly if you use other platforms to replicate this work.

<ins>Optional</ins>:
- [ ] BMP280

# Setup

There are 3 ways to use Linux with the STM32MP157C-DK2 Discovery kit:
1. Use ST's solution. For example, [STM32MPU Embedded Software distribution](https://wiki.st.com/stm32mpu/wiki/Category:STM32MPU_Embedded_Software_distribution).
2. Use an _embedded Linux build system_. For example, Buildroot, Yocto/OpenEmbedded, OpenWrt, etc.
3. Cross-compile everything manually from scratch.

> [!NOTE]
> We will use the 1<sup>st</sup> option, STM32MPU Embedded Software distribution. **Specifically**, we use the **Starter Package** of the [**STM32MP157x-DKx - software distributions**](https://wiki.st.com/stm32mpu/wiki/STM32MP157x-DKx_-_software_distributions) with the release [**STM32MPU-Ecosystem-v5.0.0**](https://wiki.st.com/stm32mpu/wiki/STM32_MPU_ecosystem_release_note_-_v5.0.0) for our STM32MP157C-DK2 Discovery kit.

## Set up workspace on the Ubuntu 22.04 host machine

_this section is written based on the article [Example of directory structure for Packages](https://wiki.st.com/stm32mpu/wiki/Example_of_directory_structure_for_Packages)_

> [!TIP]
> Click on the "Copy" icon of github to copy these commands, then open a text editor of your choice and paste the commands into it to modify the commands to suit your needs

Type the following commands to create our workspace
```
cd
mkdir STM32MPU-Ecosystem-v5.0.0
cd STM32MPU-Ecosystem-v5.0.0
```

If you read the [**STM32MP157x-DKx - software distributions**](https://wiki.st.com/stm32mpu/wiki/STM32MP157x-DKx_-_software_distributions), you will see that ST offers 3 software Packages:
* Starter Package
* Developer Package
* Distribution Package

So we create 3 directories to add more information on which software package we are specifically using.
```
mkdir Starter-Package
mkdir Developer-Package
mkdir Distribution-Package
```

Type the following command to see our current tree of directories. If the terminal says that it does not have the command `tree` and suggests a way to install it, do so to install command `tree`
```
tree $HOME/STM32MPU-Ecosystem-v5.0.0/
```

The terminal should show something like this
```
/home/tintin/STM32MPU-Ecosystem-v5.0.0/                                            
├── Developer-Package
├── Distribution-Package
└── Starter-Package

3 directories, 0 files
```

The directory `Starter-Package` will be our focus. For now, we leave the other 2 directories `Developer-Package` and `Distribution-Package` empty.
```
cd Starter-Package
```