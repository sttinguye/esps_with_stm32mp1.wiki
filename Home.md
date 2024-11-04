# Contents

1. **Introduction** \
     1.1. The STM32 MPU \
     1.2. STM32MPU Bootchain Overview

2. **Our approach to build embedded Linux system on STM32MP157C-DK2** \
     2.1. Cross-compile elements from cross-compiling toolchain \
     2.2. Buildroot \
     2.3. STM32MPU Embedded Software distribution

3. **How to read this Wiki**



# 1. Introduction

This project uses the **STM32MP157C-DK2 Discovery kit** in our project. The following image shows the board. _Image source:_ [STM32MP157C-DK2 product overview](https://www.st.com/en/evaluation-tools/stm32mp157c-dk2.html).

![STM32MP157C-DK2 board](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/ef3fbb87-d688-4b7c-b931-c4499d61d292)

The **STM32MP157C-DK2 Discovery kit** is part of ST's [STM32MP157x-DKx Discovery kits series](https://wiki.st.com/stm32mpu/wiki/Category:STM32MP15_Discovery_kits), which include STM32MP157A-DK1, STM32MP157D-DK1, **STM32MP157C-DK2**, and STM32MP157F-DK2.

Key feature of the **STM32MP157C-DK2 Discovery kit** is the **STM32MPU**, which includes an Cortex A7 dual-core (@650MHz), an Cortex M4 coprocessor (@209 MHz), and a Vivante GPU on the same chip.

To learn more about the **STM32MP157C-DK2 Discovery kits** and find documents about it, please refer to [STM32MP15 Discovery kits wiki](https://wiki.st.com/stm32mpu/wiki/Category:STM32MP15_Discovery_kits).

## 1.1. The STM32 MPU

The **STM32MP157C-DK2 Discovery kit** is based on the [STM32MP15 microprocessor](https://wiki.st.com/stm32mpu/wiki/STM32MP15_microprocessor), which is part of the [STM32 MPU microprocessor family](https://wiki.st.com/stm32mpu/wiki/Category:STM32_MPU_microprocessor_devices).

The STM32 MPU family is very cool, it embeds a STM32 MCU inside itself. The following image illustrates the idea. _Image source:_ [STM32 MPU microprocessor family](https://wiki.st.com/stm32mpu/wiki/Category:STM32_MPU_microprocessor_devices).

![STM32 MPU](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/4a0f89a7-0c7f-4e88-b6e0-0714760f7766)

To learn more about the **STM32MP15 microprocessor** and find documents about it, please refer to [STM32MP15 microprocessor wiki](https://wiki.st.com/stm32mpu/wiki/STM32MP15_microprocessor).


## 1.2. STM32MPU Bootchain Overview

### 1.2.1. Traditional bootchain

Traditionally, on Linux embedded systems, we only need a bootloader during the boot process. The bootloader loads the OS, and let the OS take control. _Image source:_ [STM32MPU boot chain overview](https://wiki.st.com/stm32mpu/wiki/Boot_chain_overview).

![Boot_chains_overview](https://github.com/user-attachments/assets/6eb80458-6ec5-443f-ae33-2f13b2f67ce8)

We generally have a concept called **2-stage booting sequence**. _Image source:_ bootlin's [Embedded Linux training](https://bootlin.com/training/embedded-linux/)

![image](https://github.com/user-attachments/assets/60441f76-21a4-44c5-bba4-072e6d09206e)

However, modern SoCs offer advanced security mechanisms that require additional firmware called _trusted firmware_. These trusted firmware are part of the bootchain and run parallel with the OS after the OS has taken control.

Generally, trusted firmware provides some services to the OS, which the OS cannot perform directly.

### 1.2.2. Hardware execution context

Our STM32MP15 is a _ARMv7_ processor.

ARM defined 4 Exception Levels (Privilege Levels) and 2 Worlds for their _ARMv7_ and _ARMv8_ processors:
* 4 Exception Levels (Privilege Levels):
  * EL0: Applications. E.g., Linux user space applications.
  * EL1: OS kernel. E.g., Linux kernel
  * EL2: Hypervisor
  * EL3: Secure Firmware, Secure Monitor

* 2 Worlds:
  * Normal World (Non Secure World): OS related stuffs e.g. Linux
  * Secure World: stuffs independent of the OS. E.g., Secure Monitor (SP_MIN or OP_TEE).

Think of the concept like a 4-by-2 Array. The following image shows an example. Source: [ARM Exception levels](https://developer.arm.com/documentation/102412/0103/Privilege-and-Exception-levels/Exception-levels).

![arm-exception-level-usage](https://github.com/user-attachments/assets/403fdae3-d7c8-4b62-93d4-4483721015e3)

Hence, we have the concept of **Hardware execution context**, which is composed of a **core**, and a **security mode (World)**.

Our **STM32MP157C-DK2 Discovery kits** has 3 hardware execution contexts:
* ${\color{red}Arm \space Cortex-A \space secure \space (TrustZone)}$ 
* ${\color{blue}Arm \space Cortex-A \space non-secure}$ 
* ${\color{purple}Arm \space Cortex-M \space non-secure}$ 

Additionally, depending on the **boot time context** or **run time context**, the **Hardware execution context** execute different firmware.

Thus, a firmware is executed on a context. _Image source:_ https://rabbitthief37.github.io/assets/article_images/2020-09-02/(Day2-1)STM32MP1_Microprocessor.pdf

![image](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/e9d03f94-637a-4481-bccb-ae7514d4ae12)

We have Trusted Firmware-A , which is a reference implementation of ${\color{red}Arm \space Cortex-A \space secure \space (TrustZone)}$ firmware provided by ARM.

### 1.2.3. Trusted Bootchain with Trusted Firware-A

ST provided a comprehensive article on the [STM32MPU32 Bootchain Overview](https://wiki.st.com/stm32mpu/wiki/Boot_chain_overview). So we will just summarize it here. For more information, please read the article.

The STM32MP15 has the following bootchain which is extended from the traditional 2-stage booting sequence mentioned above. The dotted line means that the `coprocessor` firmware, which is executed on the ${\color{purple}Arm \space Cortex-M \space non-secure}$ context, can be started by the second stage bootloader (SSBL) or Linux kernel. _Image source:_ [STM32MPU boot chain overview](https://wiki.st.com/stm32mpu/wiki/Boot_chain_overview).

![STM32MP15_boot_chain](https://github.com/user-attachments/assets/e0862965-75fd-40ef-b2f9-b3207ab7e6a8)

Furthermore, the bootchain is also called a **trusted boot** because of the involvement of Trusted Firmware-A (TF-A).

Generally, TF-A is used as a Fisrt Stage Boot Loader (FSBL) and Secure Monitor in the above image. To learn more about TF-A, you can read [ST's article on TF-A](https://wiki.st.com/stm32mpu/wiki/TF-A_overview). 

For 32-bit Arm processors (`AArch32`) like our STM32MP15, the **trusted boot** is divided into four stages (in order of execution):
* Boot loader stage 1 (BL1): trusted ROM Code.
* Boot loader stage 2 (BL2): trusted boot firmware. E.g., TF-A BL2.
* Boot loader stage 3-2 (BL32): trusted runtime firmware; BL32 acts as a secure monitor that provides secure services, such as [SCMI](https://developer.arm.com/documentation/den0022/d/) and [PSCI](https://developer.arm.com/documentation/den0022/d/), to non-secure OSs (e.g. Linux). E.g., _SP_MIN_ or _OP_TEE_.
* Boot loader stage 3-3 (BL33) non-trusted firmware. E.g., U-Boot.

Yes, there is no BL31 for `AArch32` (but it does exist in `AArch64`).

Briefly, our **trusted bootchain** is showed on the following image. _Image source:_ [ST's article on TF-A](https://wiki.st.com/stm32mpu/wiki/TF-A_overview). 

![Boot_ATF](https://github.com/user-attachments/assets/9fde9f71-328c-4654-9724-4adf0d616882)

TF-A loading steps:
1. ROM code (TF-A BL1) loads and calls TFA-BL2.
2. TF-A BL2 loads TF-A BL32 (e.g., _SP_MIN_ or _OP_TEE_).
3. TF-A BL2 loads TF-A BL33 (e.g., U-Boot).
4. TF-A BL2 calls TF-A BL32.
5. TF-A BL32 calls TF-A BL33 (e.g., U-Boot).

Therefore, the following is the full **trusted bootchain** overview. We used the bootchain diagram of STM32MP13, which does not have Cortex-M, to simplify it. _Image source:_ [STM32MPU32 Bootchain Overview](https://wiki.st.com/stm32mpu/wiki/Boot_chain_overview).

![STM32MP13_boot_chain](https://github.com/user-attachments/assets/a9a0cd59-6483-4809-b618-e764f7ed62fb)

![Boot_chains_legend](https://github.com/user-attachments/assets/af4ace7f-7cee-44c5-b975-13520cf7fe3c)



# 2. Our approach to build embedded Linux system on STM32MP157C-DK2

There are 3 ways to build embedded Linux system on STM32MP157C-DK2 Discovery kit:
1. Cross-compile elements from cross-compiling toolchain.
2. Use an _embedded Linux build system_. For example, Buildroot, Yocto/OpenEmbedded, OpenWrt, etc.
3. Use ST's solution: The [STM32MPU Embedded Software distributions for STM32MP157x-DKx](https://wiki.st.com/stm32mpu/wiki/STM32MP157x-DKx_-_software_distributions).

In our project we will go through all 3 methods:
1. _Cross-compile elements from cross-compiling toolchain_: build a cross-compiling toolchain, then use it to cross-compile a bootloader, then Linux kernel, cross-compile BusyBox executable to setup Root filesystem.
2. For _embedded Linux build system_: we use **Buildroot**.
3. For ST's solution: we use the **Starter Package**, and **Developer Package** of the **STM32MP157x-DKx - software distributions** with the release [**STM32MPU-Ecosystem-v5.0.0**](https://wiki.st.com/stm32mpu/wiki/STM32_MPU_ecosystem_release_note_-_v5.0.0) for our STM32MP157C-DK2 Discovery kit.

We have Wiki pages on how to setup for all 3 methods.


## 2.1. Cross-compile elements from cross-compiling toolchain

A minimal embedded Linux system requires 4 elements: toolchain, bootloader, kernel, and root filesystem.

We begin by using the _crosstool-NG_ cross-compiling toolchain generator to build our cross-compiling toolchain. Then we used it to cross-compile U-Boot, TF-A BL2, Linux kernel, and _BusyBox_ executable.

Additionally, we used Trivial File Transfer Protocol (TFTP) to download the compressed kernel image file and compiled Device Tre Blob to the board. Thereby minimizing plugging the SD card in and out. We also used Network File System (NFS) as an initial root filesystem (_rootfs_) so that we could easily add components to the board only by simply adding the same components on the host machine. We minimize plugging the SD card in and out to avoid errors and reduce development efforts. Finally, we put everything on a SD card and boot from it.

This method is greatly inspired by bootlin's [Embedded Linux training](https://bootlin.com/training/embedded-linux/) and the book [Mastering Embedded Linux Programming](https://www.amazon.de/-/en/Mastering-Embedded-Linux-Programming-Simmonds/dp/1784392537) by Frank Vasquez and Chris Simmonds.

Please refer to section 3 of this page where we will guide you on how to read this Wiki to replicate our work.


## 2.2. Buildroot

Buildroot is a set of Makefiles and script that automates the process of download the source code of the different software components, extract them, configure them, build them and install them. It ultimately generates a system image that is ready to be flashed, and which typically contains the bootloader, the Linux kernel image and the root filesystem. It is important to understand that Buildroot itself does not contain the source code for Linux, U-Boot or any other component: it is only a set of scripts/recipes that describes where to download the source code from, and how to build it.

In this guide outlines how to customize and streamline the Buildroot process for building and deploying a Linux system on embedded hardware like STM32MP157-DK2. Here will explain about what Buildroot is, where and which repository is needed to start and then discuss about how to build, configure and flash the system image on to SD card. The build process and important output files will also be mentioned here to give you a good understanding about working with Buildroot.


## 2.3. STM32MPU Embedded Software distribution

**STM32MPU Embedded Software distribution** is a set of software, system build, and development tools created to make it easier to work with ST's STM32MPU variants.

Briefly, **STM32MPU Embedded Software distribution** includes:
* ST's Linux distribution running on Cortex-A core: [OpenSTLinux distribution](https://wiki.st.com/stm32mpu/wiki/OpenSTLinux_distribution).
* A firmware package running on Cortex-M core: [STM32Cube MPU Packages](https://wiki.st.com/stm32mpu/wiki/Category:STM32Cube_MPU_Packages).

The following image illustrates the concept. _Image source:_ [STM32MPU Embedded Software distribution](https://wiki.stmicroelectronics.cn/stm32mpu/wiki/Category:STM32MPU_Embedded_Software_distribution).

![STM32MPU_Embedded_Software_distribution](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/8f0da30d-d855-41bb-bfac-1e5fcba566ee)

To learn the exact details, you can dive deep into these 2 articles:
* [STM32MPU Embedded Software distribution](https://wiki.st.com/stm32mpu/wiki/Category:STM32MPU_Embedded_Software_distribution)
* [STM32MPU Embedded Software architecture overview](https://wiki.st.com/stm32mpu/wiki/STM32MPU_Embedded_Software_architecture_overview)

STM32MPU Embedded Software comes with 3 Packages: _Starter Package_, _Developer Package_, _Distribution Package_.

![image](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/d08a1459-3ad3-4bcb-9d69-538b91c5b91b)

### 2.3.1. Starter Package

* To start with any STM32MP microprocessor as fast as possible.
* This Package is generated from the **Distribution Package**.

Briefly, **Starter Package** includes the software image for the **STM32MPU Embedded Software distribution**, which includes:
  * the binaries for the [OpenSTLinux distribution](https://wiki.st.com/stm32mpu/wiki/OpenSTLinux_distribution).
  * firmware example(s) for the [STM32Cube MPU Packages](https://wiki.st.com/stm32mpu/wiki/Category:STM32Cube_MPU_Packages).

The following image illustrates the concept. _Image source_: [Starter Package](https://wiki.st.com/stm32mpu/wiki/File:STM32_MPU_Embedded_Software_Starter_Package.png).

![STM32_MPU_Embedded_Software_Starter_Package](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/09d65853-5ccd-4c40-9540-652c31e57fed)

### 2.3.2. Developer Package

* To add your own developments on top of the **Starter Package** pre-built binaries.
* This Package is generated from the **Distribution Package**.

Briefly, **Developer Package** includes:
1. _Software components for Arm Cortex-A development:_
   * **Software Development Kit (SDK)**, which is based on Yocto SDK, provides _cross-development toolchain_ and more for _OpenSTLinux distribution_. You can read more about ST's [SDK for OpenSTLinux distribution](https://wiki.st.com/stm32mpu/wiki/SDK_for_OpenSTLinux_distribution).
   * Source code for:
     * **Linux kernel**
     * **U-Boot**
     * **Trusted Firmware-A (TF-A)**
     * **Open source Trusted Execution Environment (OP-TEE)**
     * and more.

2. _Software components for Arm Cortex-M development:_ the **STM32CubeMPU Package** including BSP, HAL, middlewares, and applications for M-core.

The following image illustrates the content of **Developer Package**. _Image source_: [STM32MPU Developer Package](https://wiki.st.com/stm32mpu/index.php?title=STM32MPU_Developer_Package&sfr=stm32mpu)

![344430884-6bf5c10a-c785-49e8-8a68-526bf58a794d](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/22930542-f1f7-48fc-8eeb-67cee3db46e5)

### 2.3.3. Distribution Package

To create your own Linux distribution, your own **Starter Package** and your own **Developer Package**.

_Image source:_ [STM32MPU Distribution Package](https://wiki.stmicroelectronics.cn/stm32mpu/wiki/STM32MPU_Distribution_Package)

![image](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/6aa467c6-460a-4032-bbd2-032b1c9d180f)



# 3. How to read this Wiki

You start from the Page with in the number index (e.g., "1. Setup Workspace"), then if there is a page with number index "2.", read that one and so on. After that, you can choose your path:

* If you want to cross-compile manually from cross-compiling toolchain, start from the page with "[M1]" index (e.g., "[M1] Cross‐compiling toolchain") and follow the numbering order (e.g., after page [M1] is page [M2]).

* If you prefer Buildroot, start from the page with "[B1]" index and follow the numbering order (e.g., after page [B1] is page [B2]).

* If you want to use **STM32MPU Embedded Software distribution**, then start from the page with "ST1" index (e.g., "[ST1] Setup Starter Package for the STM32MP157C‐DK2"), and follow the numbering order (e.g., after page [ST1] is page [ST2]).