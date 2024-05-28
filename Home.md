# 1. Introduction

we use the **STM32MP157C-DK2 Discovery kit** in our project. The following image shows the board. _Image source:_ [STM32MP157C-DK2 product overview](https://www.st.com/en/evaluation-tools/stm32mp157c-dk2.html).

![STM32MP157C-DK2 board](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/ef3fbb87-d688-4b7c-b931-c4499d61d292)

The **STM32MP157C-DK2 Discovery kit** is part of ST's [STM32MP157x-DKx Discovery kits series](https://wiki.st.com/stm32mpu/wiki/Category:STM32MP15_Discovery_kits), which include STM32MP157A-DK1, STM32MP157D-DK1, **STM32MP157C-DK2**, and STM32MP157F-DK2.

The **STM32MP157C-DK2 Discovery kit** is based on the [STM32MP15 microprocessor](https://wiki.st.com/stm32mpu/wiki/STM32MP15_microprocessor), which is part of the [STM32 MPU microprocessor family](https://wiki.st.com/stm32mpu/wiki/Category:STM32_MPU_microprocessor_devices).

The STM32 MPU family is very cool, it embeds a STM32 MCU inside itself. The following image illustrates the idea. _Image source:_ [STM32 MPU microprocessor family](https://wiki.st.com/stm32mpu/wiki/Category:STM32_MPU_microprocessor_devices).

![STM32 MPU](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/4a0f89a7-0c7f-4e88-b6e0-0714760f7766)

The **STM32MP157C-DK2 Discovery kit** key features:
* Cortex A7 dual-core @650MHz
* Vivante GPU
* Cortex M4 coprocessor @209 MHz

To learn more about the **STM32MP157C-DK2 Discovery kits** and find documents about it, please refer to [STM32MP15 Discovery kits wiki](https://wiki.st.com/stm32mpu/wiki/Category:STM32MP15_Discovery_kits).

To learn more about the **STM32MP157 microprocessor** and find documents about it, please refer to [STM32MP15 microprocessor wiki](https://wiki.st.com/stm32mpu/wiki/STM32MP15_microprocessor).

# 2. Hardware checklist

<ins>Must-have</ins>:
- [ ] **STM32MP157C-DK2** Discovery kit
- [ ] MicroSD card with at least 8Gb of memory
- [ ] Micro USB Type-B to USB Type-A cable
- [ ] Micro USB Type-C to USB Type-A cable
- [ ] **5V-3A** power supply
- [ ] A computer/laptop running **Ubuntu 22.04** (or 20.04).

> [!NOTE]
> we use the **STM32MP157C-DK2 Discovery kit** and a computer running **Ubuntu 22.04** so this document will refer to those devices only. Change commands/codes accordingly if you use other platforms to replicate this work.

> [!IMPORTANT]
> Regarding the STM32MP157C-DK2 Discovery kit, make sure it is assembled correctly as described in [this article](https://wiki.st.com/stm32mpu/wiki/STM32MP157x-DKx_-_hardware_description#Board_assembly).

## 2.1. Reasons why you should use Ubuntu 22.04
...to be continued


# 3. Our approach to build embedded Linux system on STM32MP157C-DK2

There are 3 ways to use Linux with the STM32MP157C-DK2 Discovery kit:
1. Use ST's solution. For example, the [STM32MPU Embedded Software distributions for STM32MP157x-DKx](https://wiki.st.com/stm32mpu/wiki/STM32MP157x-DKx_-_software_distributions).
2. Use an _embedded Linux build system_. For example, Buildroot, Yocto/OpenEmbedded, OpenWrt, etc.
3. Cross-compile everything manually from scratch.

> [!NOTE]
> We will use the 1<sup>st</sup> option, STM32MPU Embedded Software distribution. 
> 
> Specifically, we use the **Starter Package** of the **STM32MP157x-DKx - software distributions** with the release [**STM32MPU-Ecosystem-v5.0.0**](https://wiki.st.com/stm32mpu/wiki/STM32_MPU_ecosystem_release_note_-_v5.0.0) for our STM32MP157C-DK2 Discovery kit.

## 3.1. What is ST's solution: STM32MPU Embedded Software distribution?

We know that the firmwares that are executed at **boot time** of a typical embedded Linux system (based on ARM Cortex-A core) are:
* [ROM code](https://wiki.st.com/stm32mpu/wiki/STM32_MPU_ROM_code_overview) , embedded inside the MPU itself and the first ever code to be executed after reset.
* [TF-A](https://wiki.st.com/stm32mpu/wiki/TF-A_overview)
* [U-Boot](https://wiki.st.com/stm32mpu/wiki/U-Boot_overview)

Additionally, the firmwares that are executed at **run time** of a typical embedded Linux system (based on ARM Cortex-A core) are:
* [OP-TEE](https://wiki.st.com/stm32mpu/wiki/OP-TEE_overview)
* Linux
* STM32Cube (specific to STM32MPU), software package for the Cortex-M4 core.

The STM32MPU Embedded Software distribution comprises all of those firmwares mentioned above and some bonus stuffs.

To learn the exact details, you can dive deep into these 2 articles:
* [STM32MPU Embedded Software distribution](https://wiki.st.com/stm32mpu/wiki/Category:STM32MPU_Embedded_Software_distribution)
* [STM32MPU Embedded Software architecture overview](https://wiki.st.com/stm32mpu/wiki/STM32MPU_Embedded_Software_architecture_overview) .

## 3.2. What is the release STM32MPU-Ecosystem-v5.0.0

...to be continued


# 4. Set up workspace on the Ubuntu 22.04 host machine

_this section is written based on the article [Example of directory structure for Packages](https://wiki.st.com/stm32mpu/wiki/Example_of_directory_structure_for_Packages) and ST's [STM32MP157x-DK2 getting started series](https://wiki.st.com/stm32mpu/wiki/Getting_started/STM32MP1_boards/STM32MP157x-DK2)_

> [!TIP]
> Click on the Copy icon of Github's code block to copy the commands, then open a text editor of your choice and paste the commands into it to modify the commands to suit your needs, and finally paste your final commands into the Ubuntu terminal.
> 
> The following example image shows the Copy icon (in red circle).
![Copy icon](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/72f2882e-8a66-430f-8778-b7a877e5bc4b)

## 4.1. Open a terminal

Open a terminal on the Ubuntu 22.04 host computer.

![Ubuntu terminal](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/080fadf9-b9fb-4fda-a5a3-4eb00bccff9f)

> [!IMPORTANT]
> From now on, the commands in code blocks **without** any prompt (e.g., $) mean that those commands must be executed on the Ubuntu 22.04 host machine.
> 
> For example, this code block shows command `ls` without a prompt. 
> ```
> ls
> ```
> 
> A command with a prompt would look something like this: `$ ls`.
> 
> So you copy the command and paste it into the Ubuntu 22.04 host machine
> 
> ![command ls in terminal](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/33d4dd7a-34d5-4dc9-a3e7-fe561f26ffc6)

## 4.2. Check the host machine Internet access

The command below enables checking for Internet access through http/https protocols
```
wget -q www.google.com && echo "Internet access over HTTP/HTTPS is OK !" || echo "No internet access over HTTP/HTTPS ! You may need to set up a proxy."
```

The above command should return `Internet access over HTTP/HTTPS is OK !`

If it shows otherwise, a proxy for http/https protocols is required. Please find other articles online to resolve this issue if you face it.

## 4.3. Create our workspace

Create our STM32MPU workspace directory on the host computer.
```
cd
mkdir STM32MPU_workspace
cd STM32MPU_workspace
```

Type the following commands to create our workspace based on which Ecosystem we are using. Recall that we are using [STM32MPU-Ecosystem-v5.0.0](https://wiki.st.com/stm32mpu/wiki/STM32_MPU_ecosystem_release_note_-_v5.0.0), so we create directory `STM32MPU-Ecosystem-v5.0.0`.
```
mkdir STM32MPU-Ecosystem-v5.0.0
cd STM32MPU-Ecosystem-v5.0.0
```

If you read the [STM32MP157x-DKx - software distributions](https://wiki.st.com/stm32mpu/wiki/STM32MP157x-DKx_-_software_distributions), you will see that ST offers 3 software Packages:
* Starter Package
* Developer Package
* Distribution Package

So we create 3 directories to add more information on which software package we are specifically using.
```
mkdir Starter-Package
mkdir Developer-Package
mkdir Distribution-Package
```

Next, we create our STM32MPU tools directory. This is where we will install our tools to for our workspace.
```
cd ..
mkdir STM32MPU-Tools
cd STM32MPU-Tools
```

We will install the STM32CubeProgrammer **version 2.16.0** for our project. So we locate to directory `$HOME/STM32MPU_workspace/STM32MPU-Tools` and create directory `STM32CubeProgrammer-2.16.0`, this is where we will install STM32CubeProgrammer version 2.16.0 to.
```
mkdir STM32CubeProgrammer-2.16.0
```

Finally, create a temporary directory. We use this directory to store downloaded files. Normally, downloaded files are archive files, so we use this directory to uncompress the archive files.
```
cd $HOME/STM32MPU_workspace
mkdir tmp
```

## 4.4. Verify our work

Check if we have done everything so far correctly.

Type the following command to see the tree of our workspace directory. If the terminal says that it does not have the command `tree` and suggests a way to install it, please do so to install command `tree`.
```
tree $HOME/STM32MPU_workspace/
```

The terminal should show something like this
```
/home/tin/STM32MPU_workspace/
├── STM32MPU-Ecosystem-v5.0.0
│   ├── Developer-Package
│   ├── Distribution-Package
│   └── Starter-Package
├── STM32MPU-Tools
│   └── STM32CubeProgrammer-2.16.0
└── tmp

7 directories, 0 files
```