In [the previous section](https://github.com/sttinguye/esps_with_stm32mp1/wiki/%5BM4%5D-Root-filesystem-(rootfs)-and-Network-filesystem-(NFS)#boot-the-kernel-with-our-rootfs), we have successfully mounted _rootfs_. However, we still lack an `init` _application_ and hence we still cannot boot the kernel.

Furthermore, we Linux kernel needs 3 components to work:
* an `init` _application_, which starts all user applications and services.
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

Therefore, before doing anything, we need to add the binaries to our `$PATH` to use the toolchain easily.
```
export PATH=$HOME/x-tools/arm-esps-linux-musleabihf/bin:$PATH
```

Specify the cross-compiler prefix to the toolchain we built earlier, which is the tuple part before "gcc" in our cross-compiling executable name `arm-linux-gcc` in directory `$HOME/x-tools/arm-esps-linux-musleabihf/bin`.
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



## Boot the kernel with sufficient basic components

We start the ${\color{green}target}$:
1. Plug in the **micro USB Type-B to USB Type-A** cable from ${\color{blue}host \space machine}$ to ${\color{green}target}$'s `CN11`/`ST-LINK` port.

2. Open another ${\color{blue}host \space machine's \space terminal}$ window, run this command to set serial communication to the ${\color{green}target}$:
```
picocom -b 115200 /dev/ttyACM0
```

3. Now, we obtain a ${\color{green}target's \space terminal}$.

4. Power on the ${\color{green}target}$ by connecting a 5V-3A power supply into the `PWR_IN` port. The ${\color{green}target's \space terminal}$ will be active when the prompt `STM32MP>` appears.

You should reach a command line prompt



## Virtual flesystems

`ps`.
```
# ps
  PID USER       VSZ STAT COMMAND
ps: can't open '/proc': No such file or directory    
```


```
cd $HOME/embedded-linux-labs/tinysystem/nfsroot
```


```
mkdir proc sys etc
```

**Reset Board**.


```
# ps
```


```
# mount -t proc nodev /proc
```


```
# ps
```

```
# halt
```

## System confguration and startup


```
cd $HOME/embedded-linux-labs/tinysystem/nfsroot
```

`/etc/inittab` file.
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
::askfirst:-/bin/sh

# Stuff to do when restarting the init process
::restart:/sbin/init

# Stuff to do before rebooting
::ctrlaltdel:/sbin/reboot
::shutdown:/bin/umount -a -r
::shutdown:/sbin/swapoff -a
```

`etc/init.d/rcS` startup script.
```
mkdir etc/init.d/
```


```
sudo nano etc/init.d/rcS
```


```
#!/bin/sh
mount -t proc nodev /proc
mount -t sysfs nodev /sys
```


```
sudo chmod +x etc/init.d/rcS
```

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