_Prepare Hardware and set up Workspace_

> [!NOTE]
> This document is lacking images

### Hardware checklist
You will need:
* STM32MP157x-DK2 board (e.g., STM32MP157C-DK2)
* MicroSD card with at least 8Gb of memory.
* Micro USB Type-B to USB Type-A cable.
* 5V/3A power supply.
* A Computer running Ubuntu 20.04 or 22.04.

The authors use the **STM32MP157C-DK2** board and a computer running **Ubuntu 22.04** so this document will refer to those devices. \
Change commands/codes accordingly if you use other platforms to replicate this work.

### Set up Workspace on the Ubuntu 22.04 machine

> [!TIP]
> Click on the "Copy" icon of github to copy these commands, then open a text editor of your choice and paste the commands into it to modify the commands to suit your needs

Go to home directory \
```
cd
```
Create a workspace directory named `esps_ws` in home directory 
```
mkdir esps_ws esps_ws/toolchain esps_ws/bootloader esps_ws/tinysystem esps_ws/kernel
```