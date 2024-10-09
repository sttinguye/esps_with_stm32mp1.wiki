# Contents

1. **Introduction** \
     1.1. The STM32 MPU \
     1.2. Multi-core architecture concepts \
     1.3. STM32MPU Bootchain Overview

2. **Our approach to build embedded Linux system on STM32MP157C-DK2** \
     2.1. What is ST's solution: STM32MPU Embedded Software distribution? \
     2.2. Starter Package \
     2.3. Developer Package \
     2.4. Distribution Package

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

To learn more about the **STM32MP157 microprocessor** and find documents about it, please refer to [STM32MP15 microprocessor wiki](https://wiki.st.com/stm32mpu/wiki/STM32MP15_microprocessor).

## 1.2. Multi-core architecture concepts

### 1.2.1. Hardware execution contexts

ARM defined 4 Exception Levels (Privilege Levels) and 2 Worlds (Normal World and Secure World) for their _ARMv7_ and _ARMv8_ processors.

Hence, we have the concept of **Hardware execution context**, which is composed of a **core** and a **security mode (World)**.

Our **STM32MP157C-DK2 Discovery kits** has 3 hardware execution contexts:
* ${\color{red}Arm \space Cortex-A \space secure \space (TrustZone)}$ 
* ${\color{blue}Arm \space Cortex-A \space non-secure}$ 
* ${\color{purple}Arm \space Cortex-M \space non-secure}$ 

Depending on the **boot time** context or **run time** context, **Hardware execution context** execute different firmwares.

Thus, a firmware is executed on a context.

![image](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/e9d03f94-637a-4481-bccb-ae7514d4ae12)

We can: 
* manually build the firmwares from source ourselves.
* use build systems such as Buildroot and Yocto to configure and build the firmwares.
* or use ST's pre-built firmwares from ST's [STM32MPU Embedded Software](https://wiki.st.com/stm32mpu/wiki/STM32MPU_Embedded_Software_architecture_overview) and then further configure those to our needs.

### 1.2.2. Firmwares executed in the boot time contexts

* [ROM code](https://wiki.st.com/stm32mpu/wiki/STM32_MPU_ROM_code_overview) and [TF-A BL2](https://wiki.st.com/stm32mpu/wiki/TF-A_BL2_overview) are executed in ${\color{red}Arm \space Cortex-A \space secure \space (TrustZone)}$  context.
* [U-Boot](https://wiki.st.com/stm32mpu/wiki/U-Boot_overview) is executed in ${\color{blue}Arm \space Cortex-A \space non-secure}$ context.

### 1.2.3. Firmwares executed in the run time contexts

* [OP-TEE](https://wiki.st.com/stm32mpu/wiki/OP-TEE_overview) is executed in ${\color{red}Arm \space Cortex-A \space secure \space (TrustZone)}$ context
* Linux is executed in ${\color{blue}Arm \space Cortex-A \space non-secure}$ context.
* Coprocessor firmware [STM32Cube](https://wiki.st.com/stm32mpu/index.php?title=STM32CubeMP15_Package_architecture&sfr=stm32mpu) is executed in ${\color{purple}Arm \space Cortex-M \space non-secure}$ context.


## 1.3. STM32MPU Bootchain Overview

The following image shows a typical bootchain of the STM32MPU regardless of what method you use to build (manually build, Buildroot, Yocto):

![Boot_chains_overview](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/17d02c65-026b-4be1-84dc-3854708c0d9b)

Specifically, the STM32MP15 has additional services at startup.

* The ${\color{red}secure \space monitor}$, supported by the ${\color{red}Arm \space Cortex-A \space secure \space (TrustZone)}$ context. Examples of use of a secure monitor are: user authentication, key storage, and tampering management.

* The ${\color{purple}coprocessor}$ firmware, running on the ${\color{purple}Arm \space Cortex-M \space non-secure}$. This can be used to offload real-time or low-power services.

The dotted lines in the diagram mean that the ${\color{purple}coprocessor}$ can be started by the second stage bootloader (SSBL), known as “early boot”, or Linux kernel (by default).

![STM32MP_boot_chain-1](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/d7f573c0-8fb2-42cc-8cc1-09fcd13f5dc4)

The following is the full bootchain using ST's [STM32MPU Embedded Software](https://wiki.st.com/stm32mpu/wiki/STM32MPU_Embedded_Software_architecture_overview):

![Trusted_boot_chain](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/10ceb406-c355-447f-a6b7-09e807822fac)

![Boot_chains_legend](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/0e1b4b44-b080-4874-9961-15b95d9ce645)

The STM32MP15 coprocessor can be started at the SSBL level by the [U-Boot early boot](https://wiki.st.com/stm32mpu/wiki/U-Boot_overview) feature or, later, by the [Linux remoteproc framework](https://wiki.st.com/stm32mpu/wiki/Linux_remoteproc_framework_overview), depending on the application startup time-targets.

For more info, you can go to ST's [Bootchain overview](https://wiki.st.com/stm32mpu/wiki/Boot_chain_overview)



# 2. Our approach to build embedded Linux system on STM32MP157C-DK2

There are 3 ways to build embedded Linux system on STM32MP157C-DK2 Discovery kit:
1. Use ST's solution: The [STM32MPU Embedded Software distributions for STM32MP157x-DKx](https://wiki.st.com/stm32mpu/wiki/STM32MP157x-DKx_-_software_distributions).
2. Use an _embedded Linux build system_. For example, Buildroot, Yocto/OpenEmbedded, OpenWrt, etc.
3. Cross-compile manually from cross-compiling toolchain.

In our project we will go through all 3 methods:
1. For ST's solution: we use the **Starter Package**, and **Developer Package** of the **STM32MP157x-DKx - software distributions** with the release [**STM32MPU-Ecosystem-v5.0.0**](https://wiki.st.com/stm32mpu/wiki/STM32_MPU_ecosystem_release_note_-_v5.0.0) for our STM32MP157C-DK2 Discovery kit.
2. For _embedded Linux build system_: we use **Buildroot**.
3. Cross-compile manually: build crosstool-NG cross-compiling toolchain, compile U-Boot bootloader, cross-compile Linux kernel, setup BusyBox, etc..

We have Wiki pages on how to setup for all 3 methods.

We assume the readers are already familiar with _embedded Linux build system_ and Cross-compiling everything manually. The interesting thing is ST's solution. So in the following sub-sections, we give an introduction to the **STM32MPU Embedded Software distribution**.


## 2.1. What is ST's solution: STM32MPU Embedded Software distribution?

The firmwares that are executed at **boot time** and **run time** contexts are mentioned in section 1.2.2 and 1.2.3 above.

The STM32MPU Embedded Software distribution comprises all of those firmwares mentioned above and some bonus stuffs.

However, most of the firmwares from ST's STM32MPU Embedded Software are patched by ST.

![STM32MPU_Embedded_Software_distribution](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/8f0da30d-d855-41bb-bfac-1e5fcba566ee)

The following diagram shows a more detail view, you can see which firmware is executed on which context and which core.

![image](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/28a61aff-e285-4d76-8527-ebc1d3e11591)

This following diagram shows more detail about the components.

![image](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/8af7d461-a117-4322-aaec-cfa45df52ee5)

This diagram shows the libraries available.

![image](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/c93efadf-b931-4b30-bda0-43e77a14b809)

To learn the exact details, you can dive deep into these 2 articles:
* [STM32MPU Embedded Software distribution](https://wiki.st.com/stm32mpu/wiki/Category:STM32MPU_Embedded_Software_distribution)
* [STM32MPU Embedded Software architecture overview](https://wiki.st.com/stm32mpu/wiki/STM32MPU_Embedded_Software_architecture_overview)

STM32MPU Embedded Software comes with 3 Packages: Starter Package, Developer Package, Distribution Package.

![image](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/d08a1459-3ad3-4bcb-9d69-538b91c5b91b)


## 2.2. Starter Package

* To quickly and easily start with any STM32MP microprocessor device.
* This Package is generated from the Distribution Package.

![image](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/a75aca89-93c3-4b36-b5a6-a0fba89b800d)

Starter Package contains:
* ST flashable images (Yocto based images).


## 2.3. Developer Package

* To add your own developments on top of the STM32MPU Embedded Software distribution, or to replace the Starter Package pre-built binaries.
* This Package is generated from the Distribution Package.

Developer Package contains:
* SDK (Toolchain + Includes)
* Sources (Community Tarball + ST Patches + ST configs): Kernel and Boot (U-Boot, ATF)
* STM32MP1-M4 Cube

![image](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/6bf5c10a-c785-49e8-8a68-526bf58a794d)


## 2.4. Distribution Package

To create your own Linux® distribution, your own Starter Package and your own Developer Package.

![image](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/6aa467c6-460a-4032-bbd2-032b1c9d180f)



# 3. How to read this Wiki

You start from the Page with in the number index (e.g., "1. Setup Workspace and Install Tools"), then if there is a page with number index "2.", read that one and so on. After that, you can choose your path:

* If you want to use **STM32MPU Embedded Software distribution**, then start from the page with "ST1" index (e.g., "[ST1] Setup Starter Package for the STM32MP157C‐DK2"), and follow the numbering order (e.g., after page [ST1] is page [ST2]).

* If you prefer to cross-compile everything manually from cross-compiling toolchain, then start from the page with "[M1]" index (e.g., "[M1] Build cross‐compiling toolchain"), and follow up numbering order (e.g., after page [M1] is page [M2]).