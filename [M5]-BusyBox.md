In [the previous section](https://github.com/sttinguye/esps_with_stm32mp1/wiki/%5BM4%5D-Root-filesystem-(rootfs)-and-Network-filesystem-(NFS)#boot-the-kernel-with-our-rootfs), we have successfully mounted _rootfs_. However, we still lack an `init` _application_ and hence we still cannot boot the kernel.

Linux kernel needs at least 3 components to work:
* an `init` _application_ is the first user-space application to be started by kernel right after the kernel mounts the root filesystem. `init` _application_ starts all user applications and services:
  * The kernel finds and starts `init` _application_ by looking for the parameter `init=` passed to the **kernel command line**.
  * Otherwise, the kernel finds and runs `init` _application_ in other places such as `/sbin/init`.
* a Shell for user to enter commands.
* Basic _UNIX executables_ such as `cp`, `mv`, `mkdir`, etc.

This page will show how to use _BusyBox_ to setup those 3 components.



## Contents

1. **Setup**

2. **Configure BusyBox**

3. **Compile and install BusyBox**

4. **Successfully boot the Linux kernel and execute basic commands for the first time**

5. **Virtual filesystems**

6. **Supplement system configuration in directory etc/**

7. **Execute the first program on the target**

8. **Compile BusyBox with shared libraries**



## Setup

On your ${\color{blue}host \space machine's \space terminal}$, locate to directory `$HOME/STM32MPU_workspace/manual/`.
```
cd $HOME/STM32MPU_workspace/manual/
```

We will get BusyBox sources.
```
git clone https://git.busybox.net/busybox
cd busybox/
git checkout 1_36_stable
```



## Configure BusyBox

Similarly to the Linux kernel configuration, we load a default configuration `make defconfig` then modify it by `make menuconfig`. The result is a `.config` file telling BusyBox how to build and what features to include.

Recall that we built our cross-compiling toolchain in directory `$HOME/x-tools`. So the cross compiling toolchain binaries are in directory `$HOME/x-tools/arm-esps-linux-musleabihf/bin`.
1. Therefore, before doing anything, we need to add the binaries to our `$PATH` to use the toolchain easily.
```
export PATH=$HOME/x-tools/arm-esps-linux-musleabihf/bin:$PATH
```
2. Then, we specify the cross-compiler prefix to the toolchain we built earlier, which is the tuple part before "gcc" in our cross-compiling executable name `arm-linux-gcc` in directory `$HOME/x-tools/arm-esps-linux-musleabihf/bin`.
```
export CROSS_COMPILE=arm-linux-
```
3. Additionally, we need to specify which architecture to build for:
```
export ARCH=arm
```

Now we can load the default configuration on our ${\color{blue}host \space machine's \space terminal}$:
```
make defconfig
```

Then modify it using this command:
```
make menuconfig
```

Now we will surf through `menuconfig` submenus and options to modify our BusyBox.

In `Settings` submenu:
* Under `Build Options` submenu:
  * Find option `Build static binary (no shared libs)`, make sure it is ${\color{green}enabled}$. The reason is that static build means no dependencies on libraries. Hence setup will be easier. Later, we will compile using shared libraries and you will see that BusyBox binaries become smaller.
  * Find `Cross compiler prefix` option, make sure that is is `arm-linux-`.

    The following image shows an example.

    ![image](https://github.com/user-attachments/assets/4e59d249-7b76-4186-b6ec-4a3d6e814a71)

* Under `Installation Options ("make install" behavior)` submenu:
  * Find `Destination path for 'make install'` option, modify it to be `../nfsroot`.

    The following image shows an example.

    ![image](https://github.com/user-attachments/assets/4030f760-1b22-47bc-9bb4-c1b36b47d1f5)

Save and exit _menuconfig_.



## Compile and install BusyBox

${\color{blue}host \space machine's \space terminal}$, compile BusyBox:
```
make
```

We now install BusyBox to the destination path `../nfsroot/` we set in the `.config` file:
```
make install
```

Recall that we set the installation path to directory `../nfsroot/`. So we locate to it to check.
```
cd ../nfsroot/
```

On your ${\color{blue}host \space machine's \space terminal}$, type this command:
```
tree
```

You should see that we only have a single BusyBox executable `busybox`. All basic applications/utilities (e.g., `mv`, `cp`, etc.) are compiled into BusyBox executable and have symbolic links to `/bin/busybox` executable.

![single busby box executable](https://github.com/user-attachments/assets/e4303ae1-345c-422c-a5a7-dac41f8665ee)

(this creates a UNIX directory structure with symbolic links to the `busybox` executable):

On your ${\color{blue}host \space machine's \space terminal}$, type the following command to see the size of `busybox` executable.
```
ls -lh bin/busybox
```

The authors' terminal returns `1,2M`, which is quite high. We can further shrink it down by turning off features in `.config` file and compiling using shared libraries.



## Successfully boot the Linux kernel and execute basic commands for the first time

Startup the ${\color{green}target}$ as described in [Target startup sequence](https://github.com/sttinguye/esps_with_stm32mp1/wiki/%5BM2%5D-Bootloader-(TF%E2%80%90A-and-U%E2%80%90Boot)#target-startup-sequence) to obtain a ${\color{green}target's \space terminal}$.

You should see the kernel booting runs and then stops at the message `Please press Enter to activate this console.`. Press `[Enter]` and you see the prompt `~ #`. We have successfully booted the kernel on our ${\color{green}target}$! We still have an error message `can't run '/etc/init.d/rcS': No such file or directory`, we will solve it in the next section.

Recall that a Linux need 3 components: `init` _application_, Shell, and basic utilities (e.g., `mv`, `cp`, etc.). With BusyBox we have fulfilled those 3 components. BusyBox has provided us an `init` _application_, we can see it in the boot log `Run /sbin/init as init process`.

![first successful kernel boot](https://github.com/user-attachments/assets/7fb61587-b2a0-4a30-ab86-513511855eed)

Now run the command `ls` on both ${\color{blue}host \space machine's \space terminal}$ and ${\color{green}target's \space terminal}$. You should see that both terminals return the same result like the following image.

![both terminal executing ls](https://github.com/user-attachments/assets/66735118-44da-4e2a-b2b9-11049a638d93)



## Virtual filesystems

Virtual filesystems such as _proc_ and _sysfs_ have existed since the beginning of Linux. We will explain why they are essential elements of Linux in this section.

On your ${\color{green}target's \space terminal}$, enter:
```
~ # ps
```

Your ${\color{green}target's \space terminal}$ should return `ps: can't open '/proc': No such file or directory`.

`ps` command uses _proc_ virtual filesystem to get information about the running processes within the system. The _proc_ filesystem provides information about the system’ processes, kernel's information, and more. _proc_ filesystem is expected to be mounted on directory `/proc`.

The same goes for _sysfs_ virtual filesystem, _sysfs_ filesystem shows a representation of the physical devices in the system. All devices are visible in _sysfs_ filesystem. _sysfs_ is expected to be mounted on directory `/sys`.

Additionally, we need _debugfs_ because it contains debugging information of devices such as `/sys/kernel/debug/pinctrl` for pin-muxing, `/sys/kernel/debug/gpio` for GPIO debugging, and `/sys/kernel/debug/pwm` for PWM debugging. _debugfs_ is expected to be mounted on directory `/sys/kernel/debug`. However, BusyBox has alread created directory `/sys/kernel/debug` for us; we only need to mount _debugfs_ on it.

Therefore, on your ${\color{blue}host \space machine's \space terminal}$, create directory `proc/` and `sys/` under directory `$HOME/STM32MPU_workspace/manual/nfsroot`
```
cd $HOME/STM32MPU_workspace/manual/nfsroot/
mkdir proc sys
```

Now we need to mount _proc_ and _sysfs_ on directory `/proc` and `/sys` of our ${\color{green}target}$.

On your ${\color{green}target's \space terminal}$, mount _proc_ on directory `/proc`.
```
~ # mount -t proc nodev /proc
```

On your ${\color{green}target's \space terminal}$, mount _sysfs_ on directory `/sys`.
```
~ # mount -t sysfs nodev /sys
```

On your ${\color{green}target's \space terminal}$, mount _debugfs_ on directory `/sys/kernel/debug`.
```
~ # mount -t debugfs debugfs /sys/kernel/debug/
```

Now wait for about 10 seconds.

On your ${\color{green}target's \space terminal}$, run `ps` command again.
```
~ # ps
```

This time the terminal should return the running processes like the following image.

![ps command result](https://github.com/user-attachments/assets/7ec891c7-1001-4303-8d92-1a49fbf34306)

We can use the `halt` command now because _proc_ filesystem has been mounted. `halt` stops all running processes and shutdowns system.
```
~ # halt
```



## Supplement system configuration in directory `etc/`

Recall from the above section, we still have 1 error message `can't run '/etc/init.d/rcS': No such file or directory`. So this section will resolve this problem.

BusyBox's version of `init` _application_ is called _BusyBox init_. Traditional Linux distributions use different `init` _applications_. 

_BusyBox init_ starts by reading the configuration file `/etc/inittab`. _BusyBox init_ works fine without an `/etc/inittab`. If no `/etc/inittab` is found, it has the following default behavior (do not copy the following to terminal):
```
::sysinit:/etc/init.d/rcS
::askfirst:/bin/sh
```

The first line `::sysinit:/etc/init.d/rcS` runs the shell script named  `/etc/init.d/rcS` when _BusyBox init_ is started. That is the reason your ${\color{green}target's \space terminal}$ complain about `can't run '/etc/init.d/rcS': No such file or directory`.

The second line `::askfirst:-/bin/sh` prints the message `Please press Enter to activate this console.` and starts the shell when you press `[Enter]`.

We have not created an `etc/` directory yet, so let's do it. On your ${\color{blue}host \space machine's \space terminal}$, enter:
```
cd $HOME/STM32MPU_workspace/manual/nfsroot/
mkdir etc
```

On your ${\color{blue}host \space machine's \space terminal}$, create an `/etc/inittab` file.
```
sudo nano etc/inittab
```

Each line in `/etc/inittab` has a form `<id>::<action>:<process>`.

We found a sample `/etc/inittab` from [an example here](https://elixir.bootlin.com/busybox/1.36.1/source/examples/inittab), so we will use it.

However, we will make one small modification to that example. In the line `::askfirst:-/bin/sh`, we will modify it to be `ttySTM0::askfirst:/bin/sh`. The reason is that we are communicating to the ${\color{green}target}$ through serial communication and the ${\color{green}target}$ is printing messages on serial terminal. If you look carefully at the kernel boot messages, it will print `[    0.297656] printk: console [ttySTM0] enabled`. So using `ttySTM0` will avoid some potential errors.

On your ${\color{blue}host \space machine's \space terminal}$, copy the following to the file `/etc/inittab`:
```
# /etc/inittab init(8) configuration for BusyBox
#
# Copyright (C) 1999-2004 by Erik Andersen <andersen@codepoet.org>
#
#
# Note, BusyBox init doesn't support runlevels.  The runlevels field is
# completely ignored by BusyBox init. If you want runlevels, use sysvinit.
#
#
# Format for each entry: <id>:<runlevels>:<action>:<process>
#
# <id>: WARNING: This field has a non-traditional meaning for BusyBox init!
#
#	The id field is used by BusyBox init to specify the controlling tty for
#	the specified process to run on.  The contents of this field are
#	appended to "/dev/" and used as-is.  There is no need for this field to
#	be unique, although if it isn't you may have strange results.  If this
#	field is left blank, then the init's stdin/out will be used.
#
# <runlevels>: The runlevels field is completely ignored.
#
# <action>: Valid actions include: sysinit, wait, once, respawn, askfirst,
#                                  shutdown, restart and ctrlaltdel.
#
#	sysinit actions are started first, and init waits for them to complete.
#	wait actions are started next, and init waits for them to complete.
#	once actions are started next (and not waited for).
#
#	askfirst and respawn are started next.
#	For askfirst, before running the specified process, init displays
#	the line "Please press Enter to activate this console"
#	and then waits for the user to press enter before starting it.
#
#	shutdown actions are run on halt/reboot/poweroff, or on SIGQUIT.
#	Then the machine is halted/rebooted/powered off, or for SIGQUIT,
#	restart action is exec'ed (init process is replaced by that process).
#	If no restart action specified, SIGQUIT has no effect.
#
#	ctrlaltdel actions are run when SIGINT is received
#	(this might be initiated by Ctrl-Alt-Del key combination).
#	After they complete, normal processing of askfirst / respawn resumes.
#
#	Note: unrecognized actions (like initdefault) will cause init to emit
#	an error message, and then go along with its business.
#
# <process>: Specifies the process to be executed and it's command line.
#
# Note: BusyBox init works just fine without an inittab. If no inittab is
# found, it has the following default behavior:
#	::sysinit:/etc/init.d/rcS
#	::askfirst:/bin/sh
#	::ctrlaltdel:/sbin/reboot
#	::shutdown:/sbin/swapoff -a
#	::shutdown:/bin/umount -a -r
#	::restart:/sbin/init
#	tty2::askfirst:/bin/sh
#	tty3::askfirst:/bin/sh
#	tty4::askfirst:/bin/sh
#
# Boot-time system configuration/initialization script.
# This is run first except when booting in single-user mode.
#
::sysinit:/etc/init.d/rcS

# /bin/sh invocations on selected ttys
#
# Note below that we prefix the shell commands with a "-" to indicate to the
# shell that it is supposed to be a login shell.  Normally this is handled by
# login, but since we are bypassing login in this case, BusyBox lets you do
# this yourself...
#
# Start an "askfirst" shell on the console (whatever that may be)
ttySTM0::askfirst:/bin/sh
# Start an "askfirst" shell on /dev/tty2-4
tty2::askfirst:-/bin/sh
tty3::askfirst:-/bin/sh
tty4::askfirst:-/bin/sh

# /sbin/getty invocations for selected ttys
tty4::respawn:/sbin/getty 38400 tty5
tty5::respawn:/sbin/getty 38400 tty6

# Example of how to put a getty on a serial line (for a terminal)
#::respawn:/sbin/getty -L ttyS0 9600 vt100
#::respawn:/sbin/getty -L ttyS1 9600 vt100
#
# Example how to put a getty on a modem line.
#::respawn:/sbin/getty 57600 ttyS2

# Stuff to do when restarting the init process
::restart:/sbin/init

# Stuff to do before rebooting
::ctrlaltdel:/sbin/reboot
::shutdown:/bin/umount -a -r
::shutdown:/sbin/swapoff -a
```

To save and exit, press the keyboard combination `[Ctrl] + [x]`. Terminal will ask yer or no, type "y" and press `[Enter]`.

Now we create the `etc/init.d/rcS` startup script. On your ${\color{blue}host \space machine's \space terminal}$, enter:
```
mkdir etc/init.d/
sudo nano etc/init.d/rcS
```

Our startup script is a good place to put initialization commands, for example, mounting the _proc_ and _sysfs_ filesystems.
```
#!/bin/sh
mount -t proc nodev /proc
mount -t sysfs nodev /sys
mount -t debugfs debugfs /sys/kernel/debug/
```

To save and exit, press the keyboard combination `[Ctrl] + [x]`. Terminal will ask yer or no, type "y" and press `[Enter]`.

To avoid potential error like `can't run '/etc/init.d/rcS': Permission denied`. We will also run this command:
```
sudo chmod +x etc/init.d/rcS
```

Now, press the RESET button of the ${\color{green}target}$. Our embedded Linux system is quite complete now.




## Execute the first program on the target

Recall in [the previous section where we test our cross-compiling toolchain by cross-compiling a simple `hello.c` program](https://github.com/sttinguye/esps_with_stm32mp1/wiki/%5BM1%5D-Cross%E2%80%90compiling-toolchain#test-crosstool-ng), the executable `hello` is in `$HOME/STM32MPU_workspace/tmp` directory. We will copy this executable `hello` into our  ${\color{green}target}$ and execute it there.

So, on your ${\color{blue}host \space machine's \space terminal}$, copy the executable `$HOME/STM32MPU_workspace/tmp/hello` into the ${\color{green}target}$'s root filesystem, which is directoy `$HOME/STM32MPU_workspace/manual/nfsroot/`.
```
cp $HOME/STM32MPU_workspace/tmp/hello $HOME/STM32MPU_workspace/manual/nfsroot/
```

Wait for about 10 seconds.

On your ${\color{green}target's \space terminal}$, enter:
```
~ # ls
```

you should see the executable `hello`. Now, on your ${\color{green}target's \space terminal}$, execute it:
```
~ # ./hello
```

You will encounter a very misleading `-/bin/sh: ./hello: not found` error after executing the above command on the ${\color{green}target}$. This is not because the `hello` executable is not found, but because something else was not found while trying to execute this executable.

Recall in [the previous section where we test our cross-compiling toolchain by cross-compiling a simple `hello.c` program](https://github.com/sttinguye/esps_with_stm32mp1/wiki/%5BM1%5D-Cross%E2%80%90compiling-toolchain#test-crosstool-ng), we encountered the problem of missing the dynamic linker `/lib/ld-musl-armhf.so.1`. The location of dynamic linker `/lib/ld-musl-armhf.so.1` is `/home/<user>/x-tools/arm-esps-linux-musleabihf/arm-esps-linux-musleabihf/sysroot/lib/ld-musl-armhf.so.1`.

So, the actual missing piece is the `/lib/ld-musl-armhf.so.1` dynamic linker, which is the dynamic linker required to execute any program compiled with shared libraries. Additionally, in _musl_ C library, the dynamic linker also contains the C library. So we only need to copy the dynamic linker `ld-musl-armhf.so.1`, we do not need to copy other shared libraries.

We have not created `/lib` directory for our ${\color{green}target}$'s root filesystem yet. So, on your ${\color{blue}host \space machine's \space terminal}$, enter:
```
cd $HOME/STM32MPU_workspace/manual/nfsroot/
mkdir lib
```

On your ${\color{blue}host \space machine's \space terminal}$, type:
```
cp $HOME/x-tools/arm-esps-linux-musleabihf/arm-esps-linux-musleabihf/sysroot/lib/ld-musl-armhf.so.1 $HOME/STM32MPU_workspace/manual/nfsroot/lib/
```

Wait for about 10 seconds.

Now, on your ${\color{green}target's \space terminal}$, try again:
```
~ # ./hello
```

It should work by now.



## Compile BusyBox with shared libraries

Recall in the above section, we compile _BusyBox_ statically, so the _BusyBox_ executable is quite big, 1,2M. We will now take advantage of the shared libraries that are included in the `ld-musl-armhf.so.1` dynamic linker, which is on our ${\color{green}target}$.

On your ${\color{blue}host \space machine's \space terminal}$, locate to directory `$HOME/STM32MPU_workspace/manual/busybox/`.
```
cd $HOME/STM32MPU_workspace/manual/busybox/
```

Recall that we built our cross-compiling toolchain in directory `$HOME/x-tools`. So the cross compiling toolchain binaries are in directory `$HOME/x-tools/arm-esps-linux-musleabihf/bin`.
1. Therefore, before doing anything, we need to add the binaries to our `$PATH` to use the toolchain easily.
```
export PATH=$HOME/x-tools/arm-esps-linux-musleabihf/bin:$PATH
```
2. Then, we specify the cross-compiler prefix to the toolchain we built earlier, which is the tuple part before "gcc" in our cross-compiling executable name `arm-linux-gcc` in directory `$HOME/x-tools/arm-esps-linux-musleabihf/bin`.
```
export CROSS_COMPILE=arm-linux-
```
3. Additionally, we need to specify which architecture to build for:
```
export ARCH=arm
```

Now we can configure our _BusyBox_ on our ${\color{blue}host \space machine's \space terminal}$:
```
make menuconfig
```

In `Settings` submenu:
* Under `Build Options` submenu:
  * ${\color{red}Disable}$ `Build static binary (no shared libs)` option.

Save and exit.

${\color{blue}host \space machine's \space terminal}$, compile BusyBox:
```
make
```

We now install BusyBox to the destination path `../nfsroot/` we set in the `.config` file:
```
make install
```

Recall that we set the installation path to directory `../nfsroot/`. So we locate to it to check.
```
cd ../nfsroot/
```

Finally, on your ${\color{blue}host \space machine's \space terminal}$, type the following command to see the size of `busybox` executable.
```
ls -lh bin/busybox
```

The authors' terminal return `1023K`, which is about 15% smaller.