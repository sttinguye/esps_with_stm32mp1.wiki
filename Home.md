# Introduction

we use the **STM32MP157C-DK2 Discovery kit**, which is based on the **STM32MP157 microprocessor**, to do the homework/lab.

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

> [!TIP]
> Click on the "Copy" icon of github to copy these commands, then open a text editor of your choice and paste the commands into it to modify the commands to suit your needs

There are 3 ways to use Linux with the STM32MP157C-DK2 Discovery kit:
1. Use ST's solution. For example, [STM32MP157x-DKx - software distributions](https://wiki.st.com/stm32mpu/wiki/STM32MP157x-DKx_-_software_distributions)
2. Use an _embedded Linux build system_. For example, Buildroot, Yocto/OpenEmbedded, OpenWrt, etc.
3. Cross-compile everything manually from scratch.

