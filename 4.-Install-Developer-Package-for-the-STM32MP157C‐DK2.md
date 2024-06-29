# 1. Introduction

* To add your own developments on top of the STM32MPU Embedded Software distribution, or to replace the Starter Package pre-built binaries.
* This Package is generated from the Distribution Package.



# 2. Developer Package content

* SDK (Toolchain + Includes)
* Sources (Community Tarball + ST Patches + ST configs): Kernel and Boot (U-Boot, ATF)
* STM32MP1-M4 Cube

![344430884-6bf5c10a-c785-49e8-8a68-526bf58a794d](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/22930542-f1f7-48fc-8eeb-67cee3db46e5)



# 3. Install the components to develop software running on Arm Cortex-A (OpenSTLinux distribution)


## 3.1. The SDK

### 3.1.1. What is SDK and Why we need it

[SDK for OpenSTLinux distribution](https://wiki.st.com/stm32mpu/wiki/SDK_for_OpenSTLinux_distribution)

The software development kit (SDK) for the OpenSTLinux distribution is a customization of the [Yocto SDK](https://wiki.st.com/stm32mpu/wiki/SDK_for_OpenSTLinux_distribution#cite_note-yocto_sdk-1), which provides a stand-alone cross-development toolchain and libraries tailored to the contents of a specific image. The OpenSTLinux SDK is part of the STM32MPU Embedded Software Developer Package.

Using this SDK, developers take advantage of the Yocto project development environment (to quickly develop, deploy and test applications, or any other piece of software, as part of images running hardware), without having to understand all the Yocto project mechanisms that might seem somewhat complex. 

### 3.1.2. Install the SDK

**Pre-requisites**

Firstly, additional Ubuntu packages must be installed to perform basic development tasks, basic cross-compilation (via Developer Package) or more complex cross-compilation such as OpenEmbedded does (via Distribution Package): 

* Packages required by OpenEmbedded/Yocto ([details here](https://docs.yoctoproject.org/4.2.1/singleindex.html#build-host-packages)):
```
sudo apt-get update
```

```
sudo apt-get install gawk wget git diffstat unzip texinfo gcc-multilib  chrpath socat cpio python3 python3-pip python3-pexpect xz-utils debianutils iputils-ping python3-git python3-jinja2 libegl1-mesa libsdl1.2-dev pylint xterm bsdmainutils
```

```
sudo apt-get install libssl-dev libgmp-dev libmpc-dev lz4 zstd
```

* Packages needed for some "Developer Package" use cases:
```
sudo apt-get install build-essential libncurses-dev libyaml-dev libssl-dev
```

* Useful tools:
```
sudo apt-get install coreutils bsdmainutils sed curl bc lrzsz corkscrew cvs subversion mercurial nfs-common nfs-kernel-server libarchive-zip-perl dos2unix texi2html libxml2-utils
```

**Main steps**.

Go to [STM32MP1 Developer Package download page](https://www.st.com/en/embedded-software/stm32mp1dev.html#get-software)

Find the SDK for our Ubuntu 22.04 host machine. The author's machine is x86 based architecture so the authors chose `MP1-DEV-x86`.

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

Next, we move the tarball file `en.SDK-x86_64-stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21.tar.gz` to our directory `$HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package` created earlier in [this section](https://github.com/sttinguye/esps_with_stm32mp1/wiki#53-create-our-workspace).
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

It is recommended to change the permissions on the SDK installation script to be executable.
```
chmod +x stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21/sdk/st-image-weston-openstlinux-weston-stm32mp1-x86_64-toolchain-4.2.1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21.sh
```

Run the SDK installation script. 
```
./stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21/sdk/st-image-weston-openstlinux-weston-stm32mp1-x86_64-toolchain-4.2.1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21.sh -d $HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package/SDK
```
The `-d` option allows us to choose installation directory, which is `$HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package/SDK`.

The SDK is now installed in the directory `$HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package/SDK`.

Refer to [Standard SDK directory structure](https://wiki.st.com/stm32mpu/wiki/Standard_SDK_directory_structure) for details of the resulting directory structure of the installed SDK.

> [!WARNING]
> The OpenSTLinux SDK install is now complete, do not move or rename the directory `$HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package/SDK`. 

### 3.1.3. Start up the SDK

**The SDK environment setup script must be run once in each new working terminal in which you cross-compile:**

This setup script is located in the SDK installation directory `$HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package/SDK`.

```
source $HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package/SDK/environment-setup-cortexa7t2hf-neon-vfpv4-ostl-linux-gnueabi
```

The following checkings allow to ensure that the environment is correctly setup.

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


## 3.2. The OpenSTLinux BSP packages


### 3.2.1. What is OpenSTLinux BSP packages and why we need it

it is mandatory only if you want to modify the BSP (Linux kernel, TF-A, U-Boot, OP-TEE OS), or to add external out-of-tree Linux kernel modules.


### 3.2.2. Install the OpenSTLinux BSP packages

Go to [STM32MP1 Developer Package download page](https://www.st.com/en/embedded-software/stm32mp1dev.html#get-software).

Find `MP1-DEV-SRC`, which is OpenSTLinux BSP package.

![STM32MP1 Developer Package - OpenSTLinux BSP package](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/6af21814-5582-4eb8-8e8a-c4713c80e057)

Download **version 5.0.0** like in the following image. Recalls that we are using release **STM32MP1-Ecosystem-v5.0.0**.

![OpenSTLinux BSP package - version 5.0.0](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/3a031508-1024-42fa-8f77-011447716fca)

Normally, the OpenSTLinux BSP package should be downloaded as a tarball file `en.sources-stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21.tar.gz` in directory `$HOME/Downloads/`.

![downloaded tarball file of OpenSTLinux BSP package](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/1ede3ea8-3b5d-4b44-8c0f-7c82bd94239a)

If that is the case, then on your terminal, type the following command to locate to directory `$HOME/Downloads/`.
```
cd $HOME/Downloads/
```

Next, we move the tarball file `en.sources-stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21.tar.gz` to our directory `$HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package` created earlier in [this section](https://github.com/sttinguye/esps_with_stm32mp1/wiki#53-create-our-workspace).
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

The OpenSTLinux BSP components are now in directory `$HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package/stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21/sources/arm-ostl-linux-gnueabi`.



# 4. Installing the components to develop software running on Arm Cortex-M4 (STM32CubeMPU Package)


## 4.1. Install STM32CubeIDE

Go to ST's [STM32CubeIDE download page](https://www.st.com/en/development-tools/stm32cubeide.html#get-software).

Download _STM32CubeIDE Debian Linux Installer_ version **1.15.0** like the following image.

The reason choosing Debian Linux Installer is because Ubuntu is Debian based.

![STM32CubeIDE download page](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/2900a4f2-098e-4fc3-a8ae-fdc3df6259b0)

Normally, the software should be downloaded as an archive file `en.st-stm32cubeide_1.15.0_20695_20240315_1429_amd64.deb_bundle.sh.zip` in directory `$HOME/Downloads/`.

![downloaded STM32CubeIDE archive file](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/b209f327-4615-441e-bfe7-69d670157290)

If that is the case, then on your terminal, type the following command to locate to directory `$HOME/Downloads/`.
```
cd $HOME/Downloads/
```

Next, we move the archive file `en.st-stm32cubeide_1.15.0_20695_20240315_1429_amd64.deb_bundle.sh.zip`to our directory `$HOME/STM32MPU_workspace/tmp` created earlier in [this section](https://github.com/sttinguye/esps_with_stm32mp1/wiki#53-create-our-workspace).
```
mv en.st-stm32cubeide_1.15.0_20695_20240315_1429_amd64.deb_bundle.sh.zip $HOME/STM32MPU_workspace/tmp
```

On your terminal, type the following commands to locate to directory `$HOME/STM32MPU_workspace/tmp`.
```
cd $HOME/STM32MPU_workspace/tmp
```

Next, uncompress the archive file `en.stm32cubeprg-lin-v2-16-0.zip`.
```
unzip en.st-stm32cubeide_1.15.0_20695_20240315_1429_amd64.deb_bundle.sh.zip
```

Execute the extracted script to begin installing.
```
sudo sh ./st-stm32cubeide_1.15.0_20695_20240315_1429_amd64.deb_bundle.sh
```

After executing the above command, the terminal will display lots of things. You can press `q` on your keyboard to skip those and go straight to the prompt `I ACCEPT (y) / I DO NOT ACCEPT (N) [N/y]`. Remember to press `y` and hit `Enter`.

Additionally, your terminal may display the following
```
N: Download is performed unsandboxed as root as file '/home/tin/STM32MPU_workspace/tmp/makeself_dir_KY59SV/segger-jlink-udev-rules-7.94h-linux-all.deb' couldn't be accessed by user '_apt'. - pkgAcquire::Run (13: Permission denied)
STM32CubeIDE installed successfully
```
It is just a warning, STM32CubeIDE is still installed successfully. You can read more about this in [this article](https://linuxconfig.org/understanding-the-download-is-performed-unsandboxed-as-root-apt-error-in-ubuntu).

STM32CubeIDE is now successfully installed in directory `/opt/st/stm32cubeide_1.15.0`

> [!TIP]
> In case you did something wrong accidentally, you can type the following commands to uninstall STM32CubeIDE.
> ```
> sudo apt-get remove st-stm32cubeide-1.15.0 st-stlink-udev-rules st-stlink-server segger-jlink-udev-rules
> ```

Execute this command to have a shortcut of STM32CubeIDE on our Desktop.
```
cp /usr/share/applications/st-stm32cubeide-1.15.0.desktop $HOME/Desktop
```

Finally, allow the Launcher to be launched.
![Allow Launching for STM32CubeIDE](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/46a1a0ae-4230-4fa0-b9ab-bbb805d0659a)


## 4.2. Install the STM32CubeMPU Package

[STM32CubeMP1 Package download page](https://www.st.com/en/embedded-software/stm32cubemp1.html#get-software)

![STM32CubeMPU Package download page](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/72132f2a-17d2-4f7b-92c1-7531c28b3fdf)

![downloaded archive file](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/9d56f392-1d1c-43b4-90fd-b052300d26b6)

`en.STM32Cube_FW_MP1_V1.6.0.zip`

```
cd $HOME/Downloads/
```


```
mv en.STM32Cube_FW_MP1_V1.6.0.zip $HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package
```


```
cd $HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package
```

```
unzip en.STM32Cube_FW_MP1_V1.6.0.zip
```

`STM32Cube_FW_MP1_V1.6.0`

[STM32CubeMP15 Package directory structure](https://wiki.st.com/stm32mpu/wiki/STM32CubeMP15_Package#STM32CubeMP15_Package_structure)

![STM32CubeMPUPackageStructurev3](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/1e213d09-5d5f-4ac6-a910-d06da7e9c28d)

[STM32CubeMP15 Package content](https://wiki.st.com/stm32mpu/wiki/STM32CubeMP15_Package#STM32CubeMP15_Package_content)

[STM32CubeMP15 Package architecture](https://wiki.st.com/stm32mpu/wiki/STM32CubeMP15_Package_architecture)

```

```


```

```


```

```
