In [the previous section](https://github.com/sttinguye/esps_with_stm32mp1/wiki/%5BM4%5D-Root-filesystem-(rootfs)-and-Network-filesystem-(NFS)#boot-the-kernel-with-our-rootfs), we have successfully mounted _rootfs_. However, we still lack an `init` _application_ and hence we still cannot boot the kernel.

Linux kernel needs at least 3 components to work:
* an `init` _application_ is the first user-space application to be started by kernel right after the kernel mounts the root filesystem. `init` _application_ starts all user applications and services:
  * The kernel finds and starts `init` _application_ by looking for the parameter `init=` passed to the **kernel command line**.
  * Otherwise, the kernel finds and runs `init` _application_ in other places such as `/sbin/init`.
* a Shell for user to enter commands.
* Basic _UNIX executables_ such as `cp`, `mv`, `mkdir`, etc.

This page will show how to use _BusyBox_ to setup those 3 components.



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

We start the ${\color{green}target}$:
1. Plug in the **micro USB Type-B to USB Type-A** cable from ${\color{blue}host \space machine}$ to ${\color{green}target}$'s `CN11`/`ST-LINK` port.
2. Open another ${\color{blue}host \space machine's \space terminal}$ window, run this command to set serial communication to the ${\color{green}target}$:
```
picocom -b 115200 /dev/ttyACM0
```
3. Now, we obtain a ${\color{green}target's \space terminal}$.
4. Power on the ${\color{green}target}$ by connecting a 5V-3A power supply into the `PWR_IN` port.

You should see the kernel booting runs and then stops at the message `Please press Enter to activate this console.`. Press `[Enter]` and you see the prompt `~ #`. We have successfully booted the kernel on our ${\color{green}target}$! We still have an error message `can't run '/etc/init.d/rcS': No such file or directory`, we will solve it in the next section.

Recall that a Linux need 3 components: `init` _application_, Shell, and basic utilities (e.g., `mv`, `cp`, etc.). With BusyBox we have fulfilled those 3 components. BusyBox has provided us an `init` _application_, we can see it in the boot log `Run /sbin/init as init process`.

![first successful kernel boot](https://github.com/user-attachments/assets/7fb61587-b2a0-4a30-ab86-513511855eed)

Now run the command `ls` on both ${\color{blue}host \space machine's \space terminal}$ and ${\color{green}target's \space terminal}$. You should see that both terminals return the same result like the following image.

![both terminal executing ls](https://github.com/user-attachments/assets/66735118-44da-4e2a-b2b9-11049a638d93)

On your ${\color{green}target's \space terminal}$, enter:
```
~ # ps
```

Your ${\color{green}target's \space terminal}$ should return `ps: can't open '/proc': No such file or directory`.

`ps` command uses _proc_ pseudo/virtual filesystem to get information about the running processes within the system. The _proc_ filesystem provides information about the system’ processes, kernel's information, and more. _proc_ filesystem is expected to be mounted on directory `/proc`.

The same goes for _sysfs_ pseudo/virtual filesystem, _sysfs_ filesystem shows a representation of the physical devices in the machine. _sysfs_ is expected to be mounted on directory `/sys`.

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

The first line, `::sysinit:/etc/init.d/rcS`, runs the shell script named  `/etc/init.d/rcS` when _BusyBox init_ is started. That is the reason your ${\color{green}target's \space terminal}$ complain about `can't run '/etc/init.d/rcS': No such file or directory`.

The second line, ::askfirst:-/bin/sh, prints the message `Please press Enter to activate this console.` and starts the shell when you press `[Enter]`.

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

We found a sample `/etc/inittab` from [an example here](https://elixir.bootlin.com/busybox/1.36.1/source/examples/inittab), so we will use it. However, we will make one small modification to that example. In the line `::askfirst:-/bin/sh`, we will modify it to be `ttySTM0::askfirst:/bin/sh`. The reason is that we are communicating to the ${\color{green}target}$ through serial communication and the ${\color{green}target}$ is printing messages on serial terminal. So use `ttySTM0` will avoid some potential errors. ${\color{blue}host \space machine's \space terminal}$, copy the following to the file `/etc/inittab:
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
```

To save and exit, press the keyboard combination `[Ctrl] + [x]`. Terminal will ask yer or no, type "y" and press `[Enter]`.

To avoid potential error like `can't run '/etc/init.d/rcS': Permission denied`. We will also run this command:
```
sudo chmod +x etc/init.d/rcS
```

Now, press the RESET button of the ${\color{green}target}$.




## Starting the shell in a proper terminal

Before the shell prompt, you probably noticed the below warning message:
```
-/bin/sh: can't access tty; job control turned off
```

This happens because the shell specified in the `/etc/inittab` file in started by default in `/dev/console`: `::askfirst:/bin/sh`.

When nothing is specified before the leading `::`, `/dev/console` is used. However, while this device is fine for a simple shell, it is not elaborate enough to support things such as job control (`[Ctrl][c]` and `[Ctrl][z]`),
allowing to interrupt and suspend jobs.

So, to get rid of the warning message, we need init to run `/bin/sh` in a real terminal device: `ttySTM0::askfirst:/bin/sh`.


```
sudo nano etc/inittab
```

```
# Boot-time system configuration/initialization script.
# This is run first except when booting in single-user mode.
::sysinit:/etc/init.d/rcS

# /bin/sh invocations on selected ttys
#
# Note below that we prefix the shell commands with a "-" to indicate to the
# shell that it is supposed to be a login shell.  Normally this is handled by
# login, but since we are bypassing login in this case, BusyBox lets you do
# this yourself...
#
# Start an "askfirst" shell on the console (whatever that may be)
ttySTM0::askfirst:-/bin/sh

# Stuff to do when restarting the init process
::restart:/sbin/init

# Stuff to do before rebooting
::ctrlaltdel:/sbin/reboot
::shutdown:/bin/umount -a -r
::shutdown:/sbin/swapoff -a
```

Reboot the system and the message will be gone!


## Switching to shared libraries

### Finding the shared libraries

Go to directory `$HOME/embedded-linux-labs/tinysystem/data` where there is a `hello.c` program.
```
cd $HOME/embedded-linux-labs/tinysystem/data 
```

Add `$HOME/x-tools/arm-training-linux-musleabihf/bin/` to your PATH environment variable.
```
export PATH=$HOME/x-tools/arm-training-linux-musleabihf/bin:$PATH
```

Compile the simple `hello.c` program with our `arm-linux-gcc` toolchain:
```
arm-linux-gcc -o hello hello.c
```

Confim it has correctly been compiled for the ARM architecture:
```
file hello
```


```
cp hello $HOME/embedded-linux-labs/tinysystem/nfsroot/
```


```
picocom -b 115200 /dev/ttyACM0
```


```
# ./hello
```

You will encounter a very misleading `-/bin/sh: ./hello: not found` error after executing the above command on the target, which is not because the `hello` executable is not found, but because something else was not found while trying to execute this executable.

Remember that after executing the `file hello` on the host, we got:
```
tin@w530:~/embedded-linux-labs/tinysystem/data$ file hello
hello: ELF 32-bit LSB executable, ARM, EABI5 version 1 (SYSV), dynamically linked, interpreter /lib/ld-musl-armhf.so.1, not stripped
```

So, what's missing is the `/lib/ld-musl-armhf.so.1` executable, which is the dynamic linker required to execute any program compiled with shared libraries. Using the find command, look for this file in the toolchain install directory:
```
find ~/x-tools -name ld-musl-armhf.so.1
```

`tin` user.
```
/home/tin/x-tools/arm-training-linux-musleabihf/arm-training-linux-musleabihf/sysroot/lib/ld-musl-armhf.so.1 
```

Then copy the dynamic linker to the `lib/` directory on the target. However, we have not created a `lib` directory yet, so we will make it and then copy the dynamic linker into it.
```
cd $HOME/embedded-linux-labs/tinysystem/nfsroot
mkdir lib
```

Finally, we can copy the dynamic linker in to directory `lib` of the target.
```
cp $HOME/x-tools/arm-training-linux-musleabihf/arm-training-linux-musleabihf/sysroot/lib/ld-musl-armhf.so.1 $HOME/embedded-linux-labs/tinysystem/nfsroot/lib/
```

Then, running the executable again and see that the loader executes and finds out which shared libraries are missing.

In our case with the Musl C library, the dynamic linker also contains the C library, so the program should execute fine, as no further shared libraries are required.

If you still get the same error message, just try again a few seconds later. Such a delay can be needed because the NFS client can take a little time (at most 30-60 seconds) before seeing the changes made on the NFS server.

### Re-compile Busybox with shared libraries

In the above section we know that the small test program works, we are going to recompile BusyBox without the static compilation option, so that BusyBox takes advantage of the shared libraries that are now present on the target.

Before doing that, let's measure the size of the busybox executable.


```
cd $HOME/embedded-linux-labs/tinysystem/busybox/
```

`350K`.
```
ls -lh ../nfsroot/bin/busybox
```

Then, build BusyBox with shared libraries, and install it again on the target filesystem. Make sure that the system still boots and see how much smaller the busybox executable got.


```
make menuconfig
```

In `Settings` submenu:
* ${\color{red}Disable}$ `Build static binary (no shared libs)` option.

Save it.

```
make -j8
```

```
make install
```

`215K`.
```
ls -lh ../nfsroot/bin/busybox
```



## Implement a web interface for your device

Replicate `data/www/` to the `/www` directory in your target root filesystem.
```
cd $HOME/embedded-linux-labs/tinysystem/data/
cp -r www ../nfsroot/
```

Now, run the BusyBox http server from the target command line:
```
# /usr/sbin/httpd -h /www/
```

It will automatically background itself.

If you use a proxy, configure your host browser so that it doesn't go through the proxy to connect to the target IP address, or simply disable proxy usage.

Now, test that your web interface works well by opening `http://192.168.0.105/index.html` on the host.

Finish by adding the command that starts the web server to your startup script, so that it is always started on your target.
```
cd $HOME/embedded-linux-labs/tinysystem/nfsroot/
sudo nano etc/init.d/rcS
```

`/usr/sbin/httpd -h /www/`.
```
#!/bin/sh
mount -t proc nodev /proc
mount -t sysfs nodev /sys
/usr/sbin/httpd -h /www/
```