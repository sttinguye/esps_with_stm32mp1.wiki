_this section is written based on ST's [STM32MP15 Discovery kits - Starter Package](https://wiki.st.com/stm32mpu/wiki/STM32MP15_Discovery_kits_-_Starter_Package), article [Example of directory structure for Packages](https://wiki.st.com/stm32mpu/wiki/Example_of_directory_structure_for_Packages), and ST's [STM32MP157x-DK2 getting started series](https://wiki.st.com/stm32mpu/wiki/Getting_started/STM32MP1_boards/STM32MP157x-DK2)_


# 1. Introduction

As mentioned earlier, we use the **Starter Package** of the [STM32MP157x-DKx - software distributions](https://wiki.st.com/stm32mpu/wiki/STM32MP157x-DKx_-_software_distributions) with the release [STM32MPU-Ecosystem-v5.0.0](https://wiki.st.com/stm32mpu/wiki/STM32_MPU_ecosystem_release_note_-_v5.0.0) for our STM32MP157C-DK2 Discovery kit.

Therefore, this Wiki page serves as a guide to set up **Starter Package** with **STM32MPU-Ecosystem-v5.0.0** for our STM32MP157C-DK2.


# 2. Starter Package content

Starter Package includes:
* the software image for the STM32MPU Embedded Software distribution, which includes:
  * the binaries for the OpenSTLinux distribution 
  * firmware example(s) for the STM32Cube MPU Package
* the STM32CubeProgrammer tool to install this image on the STM32MP157C‐DK2

![STM32_MPU_Embedded_Software_Starter_Package](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/09d65853-5ccd-4c40-9540-652c31e57fed)

_Image source_: [Starter Package](https://wiki.st.com/stm32mpu/wiki/File:STM32_MPU_Embedded_Software_Starter_Package.png)


# 3. Install the tools

## 3.1. Install the STM32CubeProgrammer tool

Now, go to website [STM32CubeProgrammer software download page](https://www.st.com/en/development-tools/stm32cubeprog.html#get-software). This step requires you to create an ST account. Luckily, we can create a free ST account.

Download version **2.16.0** for **Linux** like in the following image. 

![STM32CubeProgrammer software v2.16.0 for Linux](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/88187d04-0f3f-4d11-951e-74084935a9f2)

Normally, the software should be downloaded as an archive file `en.stm32cubeprg-lin-v2-16-0.zip` in directory `$HOME/Downloads/`.

![downloaded archive file](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/0780c2af-a8f5-4287-8d1c-5755c026393f)

If that is the case, then on your terminal, type the following command to locate to directory `$HOME/Downloads/`
```
cd $HOME/Downloads/
```

Next, we move the archive file `en.stm32cubeprg-lin-v2-16-0.zip` to our directory `$HOME/STM32MPU_workspace/tmp` created earlier.
```
mv en.stm32cubeprg-lin-v2-16-0.zip $HOME/STM32MPU_workspace/tmp
```

On your terminal, type the following commands to locate to directory `$HOME/STM32MPU_workspace/tmp` and then uncompress the archive file `en.stm32cubeprg-lin-v2-16-0.zip`.
```
cd $HOME/STM32MPU_workspace/tmp
unzip en.stm32cubeprg-lin-v2-16-0.zip
```

The above command should generate the STM32CubeProgrammer installers. Execute this command to run the installer.
```
./SetupSTM32CubeProgrammer-2.16.0.linux
```

The following screenshots are obtained after executing the above command.

![loading screen](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/4a5fe52c-c929-4c87-bc50-f5bce9d84153)

![welcome page](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/0c108b3b-a67a-434b-b4c2-58d64ce9e904)

Click `Next` until you reach the "select installation path" screen. Click on the `Browse...` button.

![installation path](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/321004be-0fdd-4e1b-a089-188566581642)

Select the path to `$HOME/STM32MPU_workspace/STM32MPU-Tools/STM32CubeProgrammer-2.16.0`. The following image shows what we did.

![choose installation path](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/0e3a0816-d604-4a6b-a53f-ccb0992e2a48)

When you reach the "Shortcuts setup" screen, just leave everything as default (don't change anything)

![Shortcuts setup screen](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/30aa5876-0263-4226-9d7c-fe9fb8e3c23b)

When you are done, next step is to add the STM32CubeProgrammer binary path to your PATH environment variable.
```
export PATH=$HOME/STM32MPU_workspace/STM32MPU-Tools/STM32CubeProgrammer-2.16.0/bin:$PATH
```

Execute this command to check if the STM32CubeProgrammer tool is properly installed.
```
STM32_Programmer_CLI --h
```

The terminal should return something like this:

![success installation](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/85b8022e-8bae-474d-a626-5c83b8529f3b)

After installation, the STM32CubeProgrammer shortcut in your Desktop would look greyed-out like the following image

![greyed-out shortcut](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/3bf51e88-fcf8-4f3b-b0f3-36b49aa97950)

Just righ-click on it and choose "Allow Launching".

![Allow Launching](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/771211b2-2910-4d84-867e-1044c156e0e3)

## 3.2. Prepare USB serial link to flash using the STM32CubeProgrammer tool

Let's use the [USB in DFU mode](https://www.st.com/resource/en/application_note/an3156-usb-dfu-protocol-used-in-the-stm32-bootloader-stmicroelectronics.pdf) to flash the image on our microSD card.

On your terminal.

Install the libusb1.0 package, which already includes USB DFU mode.
```
sudo apt-get install libusb-1.0-0
```

Type the following commands to allow STM32CubeProgrammer to access the USB port.
```
cd $HOME/STM32MPU_workspace/STM32MPU-Tools/STM32CubeProgrammer-2.16.0/Drivers/rules
sudo cp *.* /etc/udev/rules.d/
```


# 4. Download the image and flash on the microSD card

## 4.1. Download image

Go to [STM32MP1 OpenSTLinux Starter Package download page](https://www.st.com/en/embedded-software/stm32mp1starter.html#get-software).

Download **version 5.0.0** like in the following image. Recalls that we are using release **STM32MP1-Ecosystem-v5.0.0**.

![STM32MP1-Ecosystem-v5.0.0 download](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/511634e2-0e92-4c40-9109-9e94b97d4e32)

Normally, the software should be downloaded as a tarball file `en.flash-stm32mp1-openstlinux-6-1-yocto-mickledore-mp1-v23-06-21.tar.gz` in directory `$HOME/Downloads/`.

![downloaded STM32MP1-Ecosystem-v5.0.0 archive file](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/341dc809-69af-42f0-bc8a-bc056a4bbd48)

If that is the case, then on your terminal, type the following command to locate to directory `$HOME/Downloads/`
```
cd $HOME/Downloads/
```

Next, we move the tarball file `en.flash-stm32mp1-openstlinux-6-1-yocto-mickledore-mp1-v23-06-21.tar.gz` to our directory `$HOME/STM32MPU_workspace/` created earlier.
```
mv en.flash-stm32mp1-openstlinux-6-1-yocto-mickledore-mp1-v23-06-21.tar.gz $HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Starter-Package
```

On your terminal, type the following commands to locate to directory `$HOME/STM32MPU_workspace/Starter-Package` and then uncompress the tarball file `en.flash-stm32mp1-openstlinux-6-1-yocto-mickledore-mp1-v23-06-21.tar.gz` to get the binaries for the different partitions of the image, and the Flash layout files
```
cd $HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Starter-Package
gzip -dc en.flash-stm32mp1-openstlinux-6-1-yocto-mickledore-mp1-v23-06-21.tar.gz | tar -xvzf -
```

The reasons for the above command is in this [forum answer](https://superuser.com/questions/841865/extracting-a-tar-gz-file-returns-this-does-not-look-like-a-tar-archive)

The binaries and the Flash layout files are in the directory `$HOME/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Starter-Package/stm32mp1-openstlinux-6.1-yocto-mickledore-mp1-v23.06.21/images/stm32mp1`

## 4.2. Flash image

```

```
