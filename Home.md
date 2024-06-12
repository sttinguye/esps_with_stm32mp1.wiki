# 1. Introduction

we use the **STM32MP157C-DK2 Discovery kit** in our project. The following image shows the board. _Image source:_ [STM32MP157C-DK2 product overview](https://www.st.com/en/evaluation-tools/stm32mp157c-dk2.html).

![STM32MP157C-DK2 board](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/ef3fbb87-d688-4b7c-b931-c4499d61d292)

The **STM32MP157C-DK2 Discovery kit** is part of ST's [STM32MP157x-DKx Discovery kits series](https://wiki.st.com/stm32mpu/wiki/Category:STM32MP15_Discovery_kits), which include STM32MP157A-DK1, STM32MP157D-DK1, **STM32MP157C-DK2**, and STM32MP157F-DK2.

**STM32MP157C-DK2 Discovery kit** key features:
* Cortex A7 dual-core @650MHz
* Vivante GPU
* Cortex M4 coprocessor @209 MHz

To learn more about the **STM32MP157C-DK2 Discovery kits** and find documents about it, please refer to [STM32MP15 Discovery kits wiki](https://wiki.st.com/stm32mpu/wiki/Category:STM32MP15_Discovery_kits).

## 1.1. The STM32 MPU

The **STM32MP157C-DK2 Discovery kit** is based on the [STM32MP15 microprocessor](https://wiki.st.com/stm32mpu/wiki/STM32MP15_microprocessor), which is part of the [STM32 MPU microprocessor family](https://wiki.st.com/stm32mpu/wiki/Category:STM32_MPU_microprocessor_devices).

The STM32 MPU family is very cool, it embeds a STM32 MCU inside itself. The following image illustrates the idea. _Image source:_ [STM32 MPU microprocessor family](https://wiki.st.com/stm32mpu/wiki/Category:STM32_MPU_microprocessor_devices).

![STM32 MPU](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/4a0f89a7-0c7f-4e88-b6e0-0714760f7766)

To learn more about the **STM32MP157 microprocessor** and find documents about it, please refer to [STM32MP15 microprocessor wiki](https://wiki.st.com/stm32mpu/wiki/STM32MP15_microprocessor).

## 1.2. Multi-core architecture concepts

### 1.2.1. Hardware execution contexts

ARM defined 4 Exception Levels (Privilege Levels) and 2 Worlds (Normal World and Secure World) for their ARMv7 and ARMv8 processors.

Hence, we have the concept of **Hardware execution context**, which is composed of a core and a security mode (World).

Our **STM32MP157C-DK2 Discovery kits** has 3 hardware execution contexts:
* Arm Cortex-A secure (TrustZone)
* Arm Cortex-A non secure
* Arm Cortex-M (non secure)

Depending on the **boot time** context or **run time** context, **Hardware execution context** execute different firmwares. Thus, a firmware is executed on a context.

We can: 
* manually build the firmwares from source ourselves 
* or use ST's pre-built firmwares from ST's [STM32MPU Embedded Software](https://wiki.st.com/stm32mpu/wiki/STM32MPU_Embedded_Software_architecture_overview) and then further configure those to our needs.

### 1.2.2. Firmwares executed in the boot time contexts

* [ROM code](https://wiki.st.com/stm32mpu/wiki/STM32_MPU_ROM_code_overview) and [TF-A BL2](https://wiki.st.com/stm32mpu/wiki/TF-A_BL2_overview) are executed in **Arm Cortex-A secure (TrustZone)** context.
* [U-Boot](https://wiki.st.com/stm32mpu/wiki/U-Boot_overview) is executed in **Arm Cortex-A non secure** context.

### 1.2.3. Firmwares executed in the run time contexts

* [OP-TEE](https://wiki.st.com/stm32mpu/wiki/OP-TEE_overview) is executed in **Arm Cortex-A secure (TrustZone)** context
* Linux is executed in **Arm Cortex-A non secure** context.
* Coprocessor firmware [STM32Cube](https://wiki.st.com/stm32mpu/index.php?title=STM32CubeMP15_Package_architecture&sfr=stm32mpu) is executed in **Arm Cortex-M (non secure)** context.

## 1.3. STM32MPU Bootchain Overview

ST's [Bootchain overview](https://wiki.st.com/stm32mpu/wiki/Boot_chain_overview)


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
> Regarding the **STM32MP157C-DK2 Discovery kit**, make sure it is assembled correctly as described in [this article](https://wiki.st.com/stm32mpu/wiki/STM32MP157x-DKx_-_hardware_description#Board_assembly).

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

The firmwares that are executed at **boot time** and **run time** contexts are mentioned in section 1.2.2 and 1.2.3 above.

The STM32MPU Embedded Software distribution comprises all of those firmwares mentioned above and some bonus stuffs.

However, most of the firmwares from ST's STM32MPU Embedded Software are non-official.

![STM32MPU_Embedded_Software_distribution](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/8f0da30d-d855-41bb-bfac-1e5fcba566ee)

![STM32MPU_Embedded_Software_architecture_overview](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/ca8f48f4-547f-4f13-b553-a93c76413abe)

To learn the exact details, you can dive deep into these 2 articles:
* [STM32MPU Embedded Software distribution](https://wiki.st.com/stm32mpu/wiki/Category:STM32MPU_Embedded_Software_distribution)
* [STM32MPU Embedded Software architecture overview](https://wiki.st.com/stm32mpu/wiki/STM32MPU_Embedded_Software_architecture_overview)

[STM32MP15 Linux kernel overview](https://wiki.st.com/stm32mpu/wiki/Linux_application_frameworks_overview)

![STM32MP15_Linux_kernel](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/e13237bf-9fdb-45b8-8745-d973b338c5a4)

[STM32MP15 peripherals overview](https://wiki.st.com/stm32mpu/wiki/STM32MP15_peripherals_overview)

![STM32MP1IPsOverview](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/5ba0d9b7-8f32-4450-a4a0-cccbb5b4321f)

[Linux application frameworks overview](https://wiki.st.com/stm32mpu/wiki/Linux_application_frameworks_overview)

![OpenSTLinux_OE](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/f1afe502-30d5-41fb-aa85-7a7c048bbaef)


## 3.2. What is the release STM32MPU-Ecosystem-v5.0.0

...to be continued

# 4. Set up real-life workspace

![Development_setup](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/b3d3edfb-d231-45a0-b377-e0c4a5622dc7)

![STM32MP157x-DKx_HDMI](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/9d4a4ed7-9c3f-4370-9c70-6bd58f850284)

![workspace setup](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/4131c919-f0db-4e6c-8633-794e7a77cbe6)

# 5. Set up workspace on the Ubuntu 22.04 host machine

_this section is written based on the article [Example of directory structure for Packages](https://wiki.st.com/stm32mpu/wiki/Example_of_directory_structure_for_Packages) and ST's [STM32MP157x-DK2 getting started series](https://wiki.st.com/stm32mpu/wiki/Getting_started/STM32MP1_boards/STM32MP157x-DK2)_

> [!TIP]
> Click on the Copy icon of Github's code block to copy the commands, then open a text editor of your choice and paste the commands into it to modify the commands to suit your needs, and finally paste your final commands into the Ubuntu terminal.
> 
> The following example image shows the Copy icon (in red circle).
![Copy icon](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/72f2882e-8a66-430f-8778-b7a877e5bc4b)

## 5.1. Open a terminal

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

## 5.2. Check the host machine Internet access

The command below enables checking for Internet access through http/https protocols
```
wget -q www.google.com && echo "Internet access over HTTP/HTTPS is OK !" || echo "No internet access over HTTP/HTTPS ! You may need to set up a proxy."
```

The above command should return `Internet access over HTTP/HTTPS is OK !`

If it shows otherwise, a proxy for http/https protocols is required. Please find other articles online to resolve this issue if you face it.

## 5.3. Create our workspace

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

We will install the STM32CubeProgrammer **version 2.16.0** for our project. 

The STM32CubeProgrammer is used to partition our SD cards. 

So, we locate to directory `$HOME/STM32MPU_workspace/STM32MPU-Tools` and create directory `STM32CubeProgrammer-2.16.0`, this is where we will install STM32CubeProgrammer version 2.16.0 to.
```
mkdir STM32CubeProgrammer-2.16.0
```

We will install the STM32CubeIDE **version 2.15.0** for our project. 

So we create directory `STM32CubeIDE-2.15.0`, this is where we will install STM32CubeIDE version 2.15.0 to.
```
mkdir STM32CubeIDE-2.15.0
```

Finally, create a temporary directory. We use this directory to store downloaded files. Normally, downloaded files are archive files, so we use this directory to uncompress the archive files.
```
cd $HOME/STM32MPU_workspace
mkdir tmp
```

## 5.4. Verify our work

Check if we have done everything so far correctly.

Type the following command to see the tree of our workspace directory. If the terminal says that it does not have the command `tree` and suggests a way to install it, please do so to install command `tree`.
```
tree $HOME/STM32MPU_workspace/
```

The terminal should show something like this
```
/home/tintin/STM32MPU_workspace/
├── STM32MPU-Ecosystem-v5.0.0
│   ├── Developer-Package
│   ├── Distribution-Package
│   └── Starter-Package
├── STM32MPU-Tools
│   ├── STM32CubeIDE-2.15.0
│   └── STM32CubeProgrammer-2.16.0
└── tmp

8 directories, 0 files
```


# 6 Quick links

[STM32MP157x-DK2 getting started series](https://wiki.st.com/stm32mpu/wiki/Getting_started/STM32MP1_boards/STM32MP157x-DK2)

[STM32MP15 Discovery kits - Starter Package](https://wiki.st.com/stm32mpu/wiki/STM32MP15_Discovery_kits_-_Starter_Package)

[STM32MP1 Developer Package](https://wiki.st.com/stm32mpu/wiki/STM32MP1_Developer_Package)