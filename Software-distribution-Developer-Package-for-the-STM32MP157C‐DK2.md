# 1. Introduction

to be continued...


# 2. Developer Package content

to be continued...


# 3. Install the components to develop software running on Arm Cortex-A (OpenSTLinux distribution)

## 3.1. Install the SDK

[SDK for OpenSTLinux distribution](https://wiki.st.com/stm32mpu/wiki/SDK_for_OpenSTLinux_distribution)

The software development kit (SDK) for the OpenSTLinux distribution is a customization of the [Yocto SDK](https://wiki.st.com/stm32mpu/wiki/SDK_for_OpenSTLinux_distribution#cite_note-yocto_sdk-1), which provides a stand-alone cross-development toolchain and libraries tailored to the contents of a specific image. The OpenSTLinux SDK is part of the STM32MPU Embedded Software Developer Package.

Using this SDK, developers take advantage of the Yocto project development environment (to quickly develop, deploy and test applications, or any other piece of software, as part of images running hardware), without having to understand all the Yocto project mechanisms that might seem somewhat complex. 

Go to [STM32MP1 Developer Package SDK download page](https://www.st.com/en/embedded-software/stm32mp1dev.html#get-software)

Download **version 5.0.0** like in the following image. Recalls that we are using release **STM32MP1-Ecosystem-v5.0.0**.

![STM32MP1 Developer Package SDK - STM32MP1-Ecosystem-v5.0.0 release](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/d4189378-af79-4b23-a181-80ebd9232366)

Normally, the SDK should be downloaded as a tarball file `en.SDK-x86_64-stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21.tar.gz` in directory `$HOME/Downloads/`.

![downloaded tarball file of SDK](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/7170beaf-7d75-4516-a57d-edaecfed9f38)

f that is the case, then on your terminal, type the following command to locate to directory `$HOME/Downloads/`.
```
cd $HOME/Downloads/
```

Next, we move the tarball file `en.SDK-x86_64-stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21.tar.gz` to our directory `$HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package` created earlier in [this section](https://github.com/sttinguye/esps_with_stm32mp1/wiki#53-create-our-workspace).
```
mv en.SDK-x86_64-stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21.tar.gz $HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package
```

On your terminal, type the following commands to locate to directory `$HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package` and then uncompress the tarball file `en.SDK-x86_64-stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21.tar.gz` to get the SDK installation script.
```
cd $HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package
gzip -dc en.SDK-x86_64-stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21.tar.gz | tar -xvzf -
```
The reasons for the above command is in this [forum answer](https://superuser.com/questions/841865/extracting-a-tar-gz-file-returns-this-does-not-look-like-a-tar-archive).

If needed, change the permissions on the SDK installation script so that it is executable.
```
chmod +x stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21/sdk/st-image-weston-openstlinux-weston-stm32mp1-x86_64-toolchain-4.2.1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21.sh
```

Run the SDK installation script. 
```
./stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21/sdk/st-image-weston-openstlinux-weston-stm32mp1-x86_64-toolchain-4.2.1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21.sh -d $HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package/SDK
```
Running the installation script with the `-d` option allows an installation directory to be chosen. In our case the chosen directory is `$HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package/SDK`.

The SDK is now installed in the directory `$HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package/SDK`.

Refer to [Standard SDK directory structure](https://wiki.st.com/stm32mpu/wiki/Standard_SDK_directory_structure) for details of the resulting directory structure of the installed SDK.

> [!WARNING]
> The OpenSTLinux SDK install is now complete, do not move or rename the directory `$HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package/SDK`. 



```

```

```

```

### 3.1.1. Start up the SDK

to be continued...

## 3.2. Install the OpenSTLinux BSP packages