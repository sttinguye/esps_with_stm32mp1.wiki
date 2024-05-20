_This page is written based on ST's [STM32MP15 Discovery kits - Starter Package](https://wiki.st.com/stm32mpu/wiki/STM32MP15_Discovery_kits_-_Starter_Package)_

## Starter Package content

Starter Package includes:
* the software image for the STM32MPU Embedded Software distribution, which includes:
  * the binaries for the OpenSTLinux distribution 
  * firmware example(s) for the STM32Cube MPU Package
* the STM32CubeProgrammer tool to install this image on the STM32MP157C‐DK2

![STM32_MPU_Embedded_Software_Starter_Package](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/09d65853-5ccd-4c40-9540-652c31e57fed)
[image source](https://wiki.st.com/stm32mpu/wiki/File:STM32_MPU_Embedded_Software_Starter_Package.png)

## Installing the tools

### Install the STM32CubeProgrammer tool

On your Ubuntu 22.04 host machine.

Go to website [STM32CubeProgrammer software download page](https://www.st.com/en/development-tools/stm32cubeprog.html#get-software)

Download version **2.16.0** for **Linux** like in the following image.

![STM32CubeProgrammer software v2.16.0 for Linux](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/b7137b26-20df-4afc-bcc0-e965290e671f)

Normally, the software should be downloaded as an _archive file_ `` in directory `$HOME/Downloads/`.
If that is the case, on your terminal, type the following command to locate to directory `$HOME/Downloads/`
```
cp $HOME/Downloads/
```

**... MISSING**

On your terminal, type the following commands to uncompress the _archive file_ ``.
```
unzip en.stm32cubeprog.zip
```

The above command should generate the STM32CubeProgrammer installers. Execute this command to run the installer.
```
./SetupSTM32CubeProgrammer-2.16.0.linux
```

...

Add the STM32CubeProgrammer binary to PATH environment variables
```
export PATH=<my STM32CubeProgrammer install directory>/bin:$PATH
```

### Prepare USB serial link to flash using the STM32CubeProgrammer tool

Let's use the [USB in DFU mode](https://www.st.com/resource/en/application_note/an3156-usb-dfu-protocol-used-in-the-stm32-bootloader-stmicroelectronics.pdf) to flash the image on out microSD card.

On your terminal.

Install the libusb1.0 package (including USB DFU mode)
```
sudo apt-get install libusb-1.0-0
```

Type the following commands to allow STM32CubeProgrammer to access the USB port.
```
cd <your STM32CubeProgrammer install directory>/Drivers/rules
sudo cp *.* /etc/udev/rules.d/
```

## Download the image and flash on the microSD card

### Download image

Go to [STM32MP1 OpenSTLinux Starter Package download page](https://www.st.com/en/embedded-software/stm32mp1starter.html#get-software).

Download version 5.0.0 like in the following image. ST calls it [STM32MP1-Ecosystem-v5.0.0](https://wiki.st.com/stm32mpu/wiki/STM32_MPU_ecosystem_release_note_-_v5.0.0).

![STM32MP1-Ecosystem-v5.0.0](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/a62b9bf3-8337-4211-9c30-3e3449ab471c)

Normally, the software should be downloaded as an _archive file_ `` in directory `$HOME/Downloads/`.
If that is the case, on your terminal, type the following command to locate to directory `$HOME/Downloads/`

Locate to our workspace
```
cd $HOME/STM32MPU-Ecosystem-v5.0.0/Starter-Package/
```

```

```

```

```
