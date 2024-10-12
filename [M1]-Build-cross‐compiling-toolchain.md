The **cross-compiling toolchain** runs on our ${\color{blue}host \space machine}$ but generates code for our ${\color{green}target}$ (the STM32MP157C-DK2).

There are 2 ways to build a cross-compiling toolchain: build toolchain manually, and use toolchain building utilities to build toolchain.

This page shows how to use _crosstool-NG_ toolchain generator to build cross-compiling toolchain.


## Set up

Go to `$HOME/STM32MPU_workspace/manual` directory.
```
cd $HOME/STM32MPU_workspace/manual
```

Create directory `toolchain`, we will build our toolchain in here.
```
mkdir toolchain
```

Locate to directory `toolchain`.
```
cd toolchain
```


## Install necessary packages to build crosstool-NG tool

Type in this command to install necessary packages for our ${\color{blue}host \space machine}$.
```
sudo apt install build-essential git autoconf bison flex texinfo help2man gawk libtool-bin libncurses5-dev unzip
```


## Get crosstool-NG from its source repository

We will use release `1.26.0`, which at the time is the latest release.
```
git clone https://github.com/crosstool-ng/crosstool-ng
cd crosstool-ng/
git checkout crosstool-ng-1.26.0
```


## Install crosstool-NG

[crosstool-NG installation guide](https://crosstool-ng.github.io/docs/install/) suggests 2 ways to obtain the crosstool-NG sources: download a released tarball, and cloning a repository. We will do the 2nd method, cloning the repository.

According to [crosstool-NG installation guide](https://crosstool-ng.github.io/docs/install/), run this command to generate configure script:
```
./bootstrap
```

Install crosstool-NG locally in the current directory.
```
./configure --enable-local
```

Type the `make` command to build the `ct-ng` executable of the _crosstool-NG_ toolchain generator. Note that this command itself does not build a ny toolchain.
```
make
```

Test by running
```
./ct-ng help
```


## Configure crosstool-NG

According to [crosstool-NG configuring guide]( https://crosstool-ng.github.io/docs/configuration/), crosstool-NG ships with several sample configurations (pre-configured toolchains that are known to build and work).

Run this command to list available configuration files for multiple setups. crosstool-NG calls them _samples_.
```
./ct-ng list-samples
```

We wish to load a _Cortex A7 sample_ because the STM32MP157C-DK2 has Cortex A7. However, at the time, there is no Cortex A7 sample. So we will use the _Cortex A5 sample_ and configure it further.

One of the samples listed by the command above should display the `arm-cortexa5-linux-uclibcgnueabihf`. We will load this one. 
```
./ct-ng arm-cortexa5-linux-uclibcgnueabihf
```

Run this command to further configure our sample to suit our needs
```
./ct-ng menuconfig
```

The menuconfig will be displayed like the following image
![crosstool-NG menuconfig](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/6d5a3e83-6d01-4b87-ad64-4e0b32eecc8f)

Now we will go to into some submenus to configure our toolchain.

In `Paths and misc options` submenu:
* ${\color{green}Enable}$ `Try features marked as EXPERIMENTAL`
* In `Prefix directory` option, modify it to be `${CT_PREFIX:-${HOME}/STM32MPU_workspace/STM32MPU-Tools}/${CT_HOST:+HOST-${CT_HOST}/}${CT_TARGET}`. 

However, for some reasons, on the authors' host machine, when copying `${CT_PREFIX:-${HOME}/STM32MPU_workspace/manual/toolchain}/${CT_HOST:+HOST-${CT_HOST}/}${CT_TARGET}` into the menuconfig, it gets corrupted. So, please check carefully on your case. Manually typing could be necessary.

Exit to the main menuconfig by pressing `[Esc]` key on keyboard or locate to `[Exit]` option at the bottom by pressing arrow keys `[->]` or `[<-]` on the key board and then follow by `[Enter]` key.

In `Target options` submenu:
* look for `Emit assembly for CPU` option, press Enter and modify it to be `cortex-a7`.
* look for `Use specific FPU` option, press Enter and modify it to be `vfpv4`.

![image](https://github.com/sttinguye/STM32MP1_bootlin_homework_solution/assets/131980841/ff37ee58-89e9-49e5-ad9b-7b5e5a21436a)

Exit to the main menuconfig by pressing `[Esc]` key on keyboard or locate to `[Exit]` option at the bottom by pressing arrow keys `[->]` or `[<-]` on the key board and then follow by `[Enter]` key.

In `Toolchain options` submenu:
* look for `Tuple's vendor string` option, modify it to be `esps`.
* look for `Tuple's alias` option, modify it to be `arm-linux`.

![image](https://github.com/sttinguye/STM32MP1_bootlin_homework_solution/assets/131980841/d4ce7637-4bf0-4020-95e7-f63ca7c04b40)

Exit to the main menuconfig by pressing `[Esc]` key on keyboard or locate to `[Exit]` option at the bottom by pressing arrow keys `[->]` or `[<-]` on the key board and then follow by `[Enter]` key.

In `Operating System` submenu:
* look for `Version of linux` option, choose version `6.6.x`

_This image describe the above step_ 
![image](https://github.com/sttinguye/STM32MP1_bootlin_homework_solution/assets/131980841/1d20b637-5d70-4ca2-b0cc-5ceb28efe979)

Exit to the main menuconfig by pressing `[Esc]` key on keyboard or locate to `[Exit]` option at the bottom by pressing arrow keys `[->]` or `[<-]` on the key board and then follow by `[Enter]` key.

In `C-library`
* set `C library` to `musl`. Keep the default options.

![image](https://github.com/sttinguye/STM32MP1_bootlin_homework_solution/assets/131980841/0f175ae9-515f-4eae-bc26-234c73196b96)

Exit to the main menuconfig by pressing `[Esc]` key on keyboard or locate to `[Exit]` option at the bottom by pressing arrow keys `[->]` or `[<-]` on the key board and then follow by `[Enter]` key.

In `C compiler` submenu:
* look for `Version of gcc`, modify it to be `13.2.0`.
* look for `C++`, make sure it is ${\color{green}enabled}$.

Exit to the main menuconfig by pressing `[Esc]` key on keyboard or locate to `[Exit]` option at the bottom by pressing arrow keys `[->]` or `[<-]` on the key board and then follow by `[Enter]` key.

In `Debug facilities`
* ${\color{red}Disable}$ all

Exit to the main menu.

Save it, it will display to confirm if you want to save into `.config` file. Choose OK.


## Build crosstool-NG

https://crosstool-ng.github.io/docs/build/

Run this command to build
```
./ct-ng build
```

crosstool-NG toolchain will be installed into `$HOME/STM32MPU_workspace/STM32MPU-Tools`. You can change this in the menuconfig too. However, this document will refer to this path only.


## Test crosstool-NG

Add `$HOME/STM32MPU_workspace/STM32MPU-Tools/arm-esps-linux-musleabihf/bin` to your PATH environment variable.
```
export PATH=$HOME/STM32MPU_workspace/STM32MPU-Tools/arm-esps-linux-musleabihf/bin:$PATH
```

Go to directory `$HOME/embedded-linux-labs/toolchain` where there is a `hello.c` program.
```
cd $HOME/STM32MPU_workspace/tmp
```

```
sudo nano hello.c
```

```
#include <stdlib.h>
#include <stdio.h>

int main (void)
{
   printf( "Hello world!\n" );
   return EXIT_SUCCESS;
}
```

Compile the simple `hello.c` program with `arm-linux-gcc`:
```
arm-linux-gcc -o hello hello.c
```

Confim it has correctly been compiled for the ARM architecture:
```
file hello
```

Install the QEMU user emulator, which just emulates target instruction sets, not an entire system with devices:
```
sudo apt install qemu-user
```

Now, try to run QEMU ARM user emulator:
```
qemu-arm hello
```

The terminal will display `qemu-arm: Could not open '/lib/ld-musl-armhf.so.1': No such file or directory`.

What’s happening is that `qemu-arm` is missing the shared library loader (compiled for ARM) that this binary relies on. Let’s find it in our newly compiled toolchain:
```
find $HOME/STM32MPU_workspace/STM32MPU-Tools/ -name ld-musl-armhf.so.1
```

Terminal will the PATH to it: `/home/tin/STM32MPU_workspace/STM32MPU-Tools/arm-esps-linux-musleabihf/arm-esps-linux-musleabihf/sysroot/lib/ld-musl-armhf.so.1`.

We can now use the `-L` option of `qemu-arm` to let it know where shared libraries are:
```
qemu-arm -L /home/tin/STM32MPU_workspace/STM32MPU-Tools/arm-esps-linux-musleabihf/arm-esps-linux-musleabihf/sysroot hello
```

The result will be `Hello world!`.