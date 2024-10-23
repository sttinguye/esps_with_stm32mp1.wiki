The **cross-compiling toolchain** runs on our ${\color{blue}host \space machine}$ but generates code for our ${\color{green}target}$ (the STM32MP157C-DK2).

There are 2 ways to build a cross-compiling toolchain:
* build toolchain manually.
* use toolchain building utilities to build toolchain (e.g., crosstool-NG).

This page shows how to use _crosstool-NG_ toolchain generator to build a cross-compiling toolchain.



## Contents

1. **Set up** 

2. **Get crosstool-NG from its source repository** 

3. **Install crosstool-NG** 

4. **Configure crosstool-NG** 

5. **Build crosstool-NG** 

5. **Test crosstool-NG** 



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

Type the `make` command to build the `ct-ng` executable of the _crosstool-NG_ toolchain generator. Note that this command itself does **not** build any toolchain.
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

Run this command to further configure our sample to suit our needs.
```
./ct-ng menuconfig
```

The menuconfig will be displayed like the following image.

![crosstool-NG menuconfig](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/6d5a3e83-6d01-4b87-ad64-4e0b32eecc8f)

Now we will go to into some submenus to configure our toolchain.

Enter `Paths and misc options` submenu:
* ${\color{green}Enable}$ `Try features marked as EXPERIMENTAL`.

  The following figure shows a sample.
  ![toggle try feature marked as experimental](https://github.com/user-attachments/assets/059560fb-1707-4954-807d-e8964d531d9d)

Exit to the main menuconfig by pressing `[Esc]` key on keyboard or locate to `[Exit]` option at the bottom by pressing arrow keys `[->]` or `[<-]` on the key board and then follow by `[Enter]` key.

At main menuconfig, enter `Target options` submenu:
* look for `Emit assembly for CPU` option, press Enter and modify it to be `cortex-a7`.
* look for `Use specific FPU` option, press Enter and modify it to be `vfpv4`.

  The following figure shows a sample.

  ![toggle cortexa7 and vfpv4](https://github.com/user-attachments/assets/c2c6b159-b62c-4fae-ab2b-33de66361bd1)

Exit to the main menuconfig by pressing `[Esc]` key on keyboard or locate to `[Exit]` option at the bottom by pressing arrow keys `[->]` or `[<-]` on the key board and then follow by `[Enter]` key.

At main menuconfig, enter `Toolchain options` submenu:
* look for `Tuple's vendor string` option, modify it to be `esps`.
* look for `Tuple's alias` option, modify it to be `arm-linux`.

  The following figure shows a sample.

  ![tuple string](https://github.com/user-attachments/assets/ae270783-e22d-4aed-ae7f-702d30c18e2e)

Exit to the main menuconfig by pressing `[Esc]` key on keyboard or locate to `[Exit]` option at the bottom by pressing arrow keys `[->]` or `[<-]` on the key board and then follow by `[Enter]` key.

At main menuconfig, enter `Operating System` submenu:
* look for `Version of linux` option, choose a version of Linux that is older than `6.6` but as close to it as possible. For example, author's machine shows version `6.4` as the version that is older than `6.6` and closest to `6.6`.

  The following figure shows a sample.

  ![linux version 6.4](https://github.com/user-attachments/assets/16ce40fd-6c91-45ec-b337-258a1e126291)

Exit to the main menuconfig by pressing `[Esc]` key on keyboard or locate to `[Exit]` option at the bottom by pressing arrow keys `[->]` or `[<-]` on the key board and then follow by `[Enter]` key.

At main menuconfig, enter `C-library`.
* set `C library` to `musl`. Keep the default options.

The following figure shows a sample.

![musl](https://github.com/user-attachments/assets/fa5ea231-d4ab-4e5e-a4e9-4416b451e9be)

Exit to the main menuconfig by pressing `[Esc]` key on keyboard or locate to `[Exit]` option at the bottom by pressing arrow keys `[->]` or `[<-]` on the key board and then follow by `[Enter]` key.

At main menuconfig, enter `C compiler` submenu:
* look for `Version of gcc`, make sure it is version `13.2.0`.
* look for `C++`, make sure it is ${\color{green}enabled}$.

  The following figure shows a sample.

  ![image](https://github.com/user-attachments/assets/9091c473-2727-4ada-bc4a-689bb85a9e3d)

Exit to the main menuconfig by pressing `[Esc]` key on keyboard or locate to `[Exit]` option at the bottom by pressing arrow keys `[->]` or `[<-]` on the key board and then follow by `[Enter]` key.

In `Debug facilities`
* ${\color{red}Disable}$ all by pressing the `[N]` key for each option.

Exit to the main menu.

Save it, it will display to confirm if you want to save into `.config` file. Choose OK.

![saving menuconfig](https://github.com/user-attachments/assets/7df69fda-a2da-4686-b33f-cbf76248805f)

The terminal should display the following.

![terminal display](https://github.com/user-attachments/assets/46723574-dcb3-4f8f-b13d-600c3a796b77)


## Build crosstool-NG

Run this command to build our toolchain based on our configuration.
```
./ct-ng build
```

If this is your first time building, it will take some time to build. In the author's case, it took 25 minutes.

Our toolchain will be installed by default in `$HOME/x-tools/`. You can change this in the _menuconfig_ too. However, this document will refer to this path only.

Important build results:
* `$HOME/x-tools/arm-esps-linux-musleabihf/bin` directory contains our cross-compiling toolchain binaries.
* `$HOME/x-tools/arm-esps-linux-musleabihf/arm-esps-linux-musleabihf/sysroot/` _sysroot_ directory.


## Test crosstool-NG

Add `$HOME/x-tools/arm-esps-linux-musleabihf/bin` to your PATH environment variable.
```
export PATH=$HOME/x-tools/arm-esps-linux-musleabihf/bin:$PATH
```

Locate to directory `$HOME/STM32MPU_workspace/tmp`.
```
cd $HOME/STM32MPU_workspace/tmp
```

We create a simple C file here to test.
```
sudo nano hello.c
```

Copy the following code snippet to your `hello.c` file.
```
#include <stdlib.h>
#include <stdio.h>

int main (void)
{
   printf("hello world!\n");
   return 0;
}
```

Press the keyboard combination`[Ctrl]+[x]`. Terminal will ask yer or no, type "y" and press enter.

Check our file by printing it out
```
cat hello.c
```

Compile our simple `hello.c` file with our toolchain binary `arm-linux-gcc`:
```
arm-linux-gcc -o hello hello.c
```

Confim it has correctly been compiled for the ARM architecture:
```
file hello
```

The result should be `hello: ELF 32-bit LSB executable, ARM, EABI5 version 1 (SYSV), dynamically linked, interpreter /lib/ld-musl-armhf.so.1, not stripped`. The message means that our `hello.c` program is compiled with shared libraries and it needs the dynamic linker `/lib/ld-musl-armhf.so.1`.

We can use the QEMU User Emulator to emulate our ${\color{green}target}$ instruction sets and test our executable on it. Type the following command to install QEMU User Emulator.
```
sudo apt install qemu-user
```

Now, try to run QEMU ARM User Emulator:
```
qemu-arm hello
```

If this is your first time running the above command, the terminal will likely display error `qemu-arm: Could not open '/lib/ld-musl-armhf.so.1': No such file or directory`. Basically, it means our binary `arm-linux-gcc` needs the dynamic linker `/lib/ld-musl-armhf.so.1` but it is missing. Type the following command to find i.
```
find $HOME/x-tools -name ld-musl-armhf.so.1
```

The terminal will display the location of our shared library loader `ld-musl-armhf.so.1`, which is `/home/tin/x-tools/arm-esps-linux-musleabihf/arm-esps-linux-musleabihf/sysroot/lib/ld-musl-armhf.so.1` on the authors' ${\color{blue}host \space machine's \space terminal}$.

> [!IMPORTANT]
> Your ${\color{blue}host \space machine's \space terminal}$ will return slightly different result because your ${\color{blue}host \space machine}$'s username will likely not `tin` like us. For example if your ${\color{blue}host \space machine}$'s username is `bob`, your ${\color{blue}host \space machine's \space terminal}$ will return `/home/bob/x-tools/arm-esps-linux-musleabihf/arm-esps-linux-musleabihf/sysroot/lib/ld-musl-armhf.so.1`.

Type the following command to use qemu-arm properly:
```
qemu-arm -L /home/<user>/x-tools/arm-esps-linux-musleabihf/arm-esps-linux-musleabihf/sysroot/ hello
```

Remember to replace `<user>` by your username. So for the authors' case, we type `qemu-arm -L /home/tin/x-tools/arm-esps-linux-musleabihf/arm-esps-linux-musleabihf/sysroot/ hello`.

The result should be `hello world!` on our ${\color{blue}host \space machine's \space terminal}$.