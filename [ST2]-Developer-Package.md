As mentioned earlier, we use the **Starter Package** and **Developer Package** of the [STM32MP157x-DKx - software distributions](https://wiki.st.com/stm32mpu/wiki/STM32MP157x-DKx_-_software_distributions) with the release [STM32MPU-Ecosystem-v5.0.0](https://wiki.st.com/stm32mpu/wiki/STM32_MPU_ecosystem_release_note_-_v5.0.0) for our ${\color{green}target}$ (**STM32MP157C-DK2** Discovery kit).

Previously, we have setup the **Starter Package** for our ${\color{green}target}$.

Therefore, this Wiki page serves as a guide to set up **Developer Package** with **STM32MPU-Ecosystem-v5.0.0** for our ${\color{green}target}$.



# Contents

1. **Developer Package content** 

2. **Setup** 

3. **Install components for Arm Cortex-A development** \
   3.1. SDK \
   3.2. OpenSTLinux BSP packages 

4. **Install components for Arm Cortex-M4 development (STM32CubeMP1 Package)** 

5. **Test the target with a hello-world application**



# 1. Developer Package content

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



# 2. Setup

Make sure your workspace is setup as described in [this setup](https://github.com/sttinguye/esps_with_stm32mp1/wiki/1.-Setup-Workspace#22-maximal-setup). Additionally, you must install the _STM32CubeIDE_ as described in [this section](https://github.com/sttinguye/esps_with_stm32mp1/wiki/2.-Install-Tools-(optional)#2-stm32cubeide).

On your ${\color{blue}host \space machine's \space terminal}$, install additional packages required by OpenEmbedded/Yocto ([details](https://docs.yoctoproject.org/4.2.1/singleindex.html#build-host-packages)):
```
sudo apt-get update
sudo apt-get install gawk wget git diffstat unzip texinfo gcc-multilib  chrpath socat cpio python3 python3-pip python3-pexpect xz-utils debianutils iputils-ping python3-git python3-jinja2 libegl1-mesa libsdl1.2-dev pylint xterm bsdmainutils
sudo apt-get install libssl-dev libgmp-dev libmpc-dev lz4 zstd
```

On your ${\color{blue}host \space machine's \space terminal}$, install packages needed for **Developer Package**:
```
sudo apt-get install build-essential libncurses-dev libyaml-dev libssl-dev
sudo apt-get install coreutils bsdmainutils sed curl bc lrzsz corkscrew cvs subversion mercurial nfs-common nfs-kernel-server libarchive-zip-perl dos2unix texi2html libxml2-utils
```



# 3. Install components for Arm Cortex-A development


## 3.1. SDK

### 3.1.1. Install SDK

Go to [STM32MP1 Developer Package download page](https://www.st.com/en/embedded-software/stm32mp1dev.html#get-software). Find the SDK for our **Ubuntu 22.04** ${\color{blue}host \space machine}$. The author's machine is **x86 based architecture** so the authors chose `MP1-DEV-x86`.

> [!TIP]
> If your host machine is ARM based, you can look up at [ST's guide for ARM based machine](https://wiki.st.com/stm32mpu/wiki/STM32MP1_Developer_Package#Installing_the_SDK) for your case.

![STM32MP1 Developer Package SDK for x86 system](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/84ef024b-33e0-40de-b6f7-2474d9a42e85)

Download **version 5.0.0** like in the following image. Recalls that we are using release **STM32MP1-Ecosystem-v5.0.0**.

![STM32MP1 Developer Package SDK - STM32MP1-Ecosystem-v5.0.0 release](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/d2fac5ba-219d-4fde-ad21-4f03a26d7058)

Normally, the SDK should be downloaded as a tarball file `en.SDK-x86_64-stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21.tar.gz` in directory `$HOME/Downloads/`.

![downloaded tarball file of SDK](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/7170beaf-7d75-4516-a57d-edaecfed9f38)

If that is the case, then on your terminal, type the following command to locate to directory `$HOME/Downloads/`.
```
cd $HOME/Downloads/
```

Next, we move the tarball file `en.SDK-x86_64-stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21.tar.gz` to our directory `$HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package` created earlier.
```
mv en.SDK-x86_64-stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21.tar.gz $HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package
```

On your terminal, type the following commands to locate to directory `$HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package`.
```
cd $HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package
```

Next, uncompress the tarball file `en.SDK-x86_64-stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21.tar.gz` to get the SDK installation script.
```
gzip -dc en.SDK-x86_64-stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21.tar.gz | tar -xvzf -
```
The reason why the above command is quite complex for an uncompress job is in this [forum answer](https://superuser.com/questions/841865/extracting-a-tar-gz-file-returns-this-does-not-look-like-a-tar-archive).

It is recommended to change the permissions of the SDK installation script to be executable.
```
chmod +x stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21/sdk/st-image-weston-openstlinux-weston-stm32mp1-x86_64-toolchain-4.2.1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21.sh
```

Run the SDK installation script. 
```
./stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21/sdk/st-image-weston-openstlinux-weston-stm32mp1-x86_64-toolchain-4.2.1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21.sh -d $HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package/SDK
```
* The `-d` option allows us to choose installation directory, which is `$HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package/SDK`.

The SDK is now installed in the directory `$HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package/SDK`.

For specific explanations about each file and directory of `SDK` directory, please refer to [Standard SDK directory structure](https://wiki.st.com/stm32mpu/wiki/Standard_SDK_directory_structure).

> [!WARNING]
> The OpenSTLinux SDK install is now complete, do **NOT** move or rename the directory `$HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package/SDK`. 

### 3.1.2. Test SDK

> [!IMPORTANT]
> The SDK environment setup script must be run once in each new working terminal in which you cross-compile.

This setup script is located in the SDK installation directory `$HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package/SDK`.
```
source $HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package/SDK/environment-setup-cortexa7t2hf-neon-vfpv4-ostl-linux-gnueabi
```

The following commands help us check if the environment is correctly setup. Type the following commands on your ${\color{blue}host \space machine's \space terminal}$.

* Check the target architecture. Terminal should return `arm`.
```
echo $ARCH
```

* Check the toolchain binary prefix for the target tools. Terminal should return `arm-ostl-linux-gnueabi-`.
```
echo $CROSS_COMPILE
```

* Check the C compiler version.
```
$CC --version
```

Terminal should return
```
arm-ostl-linux-gnueabi-gcc (GCC) 12.2.0
Copyright (C) 2022 Free Software Foundation, Inc.
This is free software; see the source for copying conditions. There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
```

* Check that the SDK version is the expected one. Terminal should return `4.2.1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21`.
```
echo $OECORE_SDK_VERSION
```

If any of the above commands fails or does not return the expected result, try to reinstall the SDK. 

Otherwise, The OpenSTLinux SDK is started. 


## 3.2. OpenSTLinux BSP packages

It is mandatory if you want to modify the BSP (Linux kernel, TF-A, U-Boot, OP-TEE OS), or to add external out-of-tree Linux kernel modules.

### 3.2.1. Install OpenSTLinux BSP packages

Go to [STM32MP1 Developer Package download page](https://www.st.com/en/embedded-software/stm32mp1dev.html#get-software) again.

Find `MP1-DEV-SRC`, which is _OpenSTLinux BSP_ package.

![STM32MP1 Developer Package - OpenSTLinux BSP package](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/6af21814-5582-4eb8-8e8a-c4713c80e057)

Download **version 5.0.0** like in the following image. Recalls that we are using release **STM32MP1-Ecosystem-v5.0.0**.

![OpenSTLinux BSP package - version 5.0.0](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/3a031508-1024-42fa-8f77-011447716fca)

Normally, the OpenSTLinux BSP package should be downloaded as a tarball file `en.sources-stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21.tar.gz` in directory `$HOME/Downloads/`.

![downloaded tarball file of OpenSTLinux BSP package](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/1ede3ea8-3b5d-4b44-8c0f-7c82bd94239a)

If that is the case, then on your terminal, type the following command to locate to directory `$HOME/Downloads/`.
```
cd $HOME/Downloads/
```

Next, we move the tarball file `en.sources-stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21.tar.gz` to our directory `$HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package` created earlier.
```
mv en.sources-stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21.tar.gz $HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package
```

On your terminal, type the following commands to locate to directory `$HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package`.
```
cd $HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package
```

Next, uncompress the tarball file `en.sources-stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21.tar.gz` to get the OpenSTLinux BSP package.
```
gzip -dc en.sources-stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21.tar.gz | tar -xvzf -
```
The reason why the above command is quite complex for an uncompress job is in this [forum answer](https://superuser.com/questions/841865/extracting-a-tar-gz-file-returns-this-does-not-look-like-a-tar-archive).

The _OpenSTLinux BSP_ components are now in directory `$HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package/stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21/sources/arm-ostl-linux-gnueabi`.

For specific explanations about each file and directory in _OpenSTLinux BSP_ directory `stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21/sources/arm-ostl-linux-gnueabi`, please refer to [here](https://wiki.st.com/stm32mpu/wiki/STM32MPU_Developer_Package#Installing_the_OpenSTLinux_BSP_packages).



# 4. Install components for Arm Cortex-M4 development (STM32CubeMPU Package)

Go to [STM32CubeMP1 Package download page](https://www.st.com/en/embedded-software/stm32cubemp1.html#get-software).

Download _STM32CubeMP1_ package version `1.6.0` like the following image.

![STM32CubeMPU Package download page](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/72132f2a-17d2-4f7b-92c1-7531c28b3fdf)

Normally, the software should be downloaded as an archive file `en.STM32Cube_FW_MP1_V1.6.0.zip` in directory `$HOME/Downloads/`.

![downloaded archive file](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/9d56f392-1d1c-43b4-90fd-b052300d26b6)

If that is the case, then on your terminal, type the following command to locate to directory `$HOME/Downloads/`.
```
cd $HOME/Downloads/
```

Next, we move the archive file `en.STM32Cube_FW_MP1_V1.6.0.zip` to our directory `$HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package` created earlier.
```
mv en.STM32Cube_FW_MP1_V1.6.0.zip $HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package
```

On your terminal, type the following commands to locate to directory `$HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package`.
```
cd $HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package
```

Next, uncompress the archive file `en.STM32Cube_FW_MP1_V1.6.0.zip`.
```
unzip en.STM32Cube_FW_MP1_V1.6.0.zip
```

The result is directory `STM32Cube_FW_MP1_V1.6.0`.

For specific explanations about each file and directory in _STM32CubeMP1_ directory `STM32Cube_FW_MP1_V1.6.0`, please refer to [STM32CubeMP15 Package structure](https://wiki.st.com/stm32mpu/wiki/STM32CubeMP15_Package#STM32CubeMP15_Package_structure).



# 5. Test the target with a hello-world application

We can create, build and execute a simple C code application using the freshly installed SDK.

Please head to this ST's [article on creating a hello world application with GTK](https://wiki.st.com/stm32mpu/wiki/Getting_started/STM32MP1_boards/STM32MP157x-DK2/Develop_on_Arm%C2%AE_Cortex%C2%AE-A7/Create_a_simple_hello-world_application) for instructions.