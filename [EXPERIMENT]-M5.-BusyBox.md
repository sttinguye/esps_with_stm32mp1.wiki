# Tiny embedded system with BusyBox


## Setup


```
cd $HOME/embedded-linux-labs/kernel/linux/
```

```
cat .config | grep CONFIG_DEVTMPFS_MOUNT
```


```
export PATH=$HOME/x-tools/arm-training-linux-musleabihf/bin:$PATH
```


```
export ARCH=arm
export CROSS_COMPILE=arm-linux-
```


```
make menuconfig
```

Go to `File systems` submenu, ensure that `Network File Systems` is ${\color{green}enabled}$.

![image](https://github.com/sttinguye/STM32MP1_bootlin_homework_solution/assets/131980841/bbd6e44d-9f00-4823-9042-a2aa2b8c7b4a)

Go to `Device Drivers` submenu -> `Generic Driver Options` submenu:
* Ensure that option `Automount devtmpfs at /dev, after the kernel mounted the rootfs` is ${\color{green}enabled}$.


## Setting up the NFS server


```
cd $HOME/embedded-linux-labs/tinysystem/
```


```
mkdir nfsroot
```


```
sudo apt install nfs-kernel-server
```


```
sudo nano /etc/exports
```

```
/home/<user>/embedded-linux-labs/tinysystem/nfsroot <board IP address>(rw,no_root_squash,no_subtree_check)
```

`192.168.0.105` and `tin`.
```
/home/tin/embedded-linux-labs/tinysystem/nfsroot 192.168.0.105(rw,no_root_squash,no_subtree_check)
```


```
sudo exportfs -r
```


## Booting the system


```
picocom -b 115200 /dev/ttyACM0
```

Press `Ctrl + [c]`.


```
STM32MP> setenv bootargs ${bootargs} root=/dev/nfs ip=192.168.0.105 nfsroot=192.168.0.102:/home/tin/embedded-linux-labs/tinysystem/nfsroot,nfsvers=3,tcp rw
```


```
STM32MP> saveenv
```


```
[    4.461859] VFS: Mounted root (nfs filesystem) on device 0:15. 
```

`/var/log/syslog`

```
[    4.468333] devtmpfs: error mounting -2    
```

This happens because the kernel is trying to mount the _devtmpfs_ filesystem in `/dev/` in the root filesystem.

This virtual filesystem contains device files (such as `ttyS0`) for all the devices known to the kernel, and with `CONFIG_DEVTMPFS_MOUNT`, our kernel tries to automatically mount _devtmpfs_ on `/dev`.

To address this, just create a `dev` directory under `nfsroot` and reboot.
```
mkdir nfsroot/dev
```

```
[    4.361957] devtmpfs: mounted
```

Now, the kernel should complain for the last time, saying that it can’t find an `init` application:
```
[    4.499566] Kernel panic - not syncing: No working init found.  Try passing init= option to kernel. See Linux Documentation/admin-guide/init.rst for guidance.
```


## Root flesystem with BusyBox


```
cd $HOME/embedded-linux-labs/tinysystem/
git clone https://git.busybox.net/busybox
cd busybox/
git checkout 1_36_stable
```


```
cd $HOME/embedded-linux-labs/tinysystem/data 
```

`ls`
```
tin@w530:~/embedded-linux-labs/tinysystem/data$ ls
busybox-1.36.config  hello.c  www
```


```
cp busybox-1.36.config $HOME/embedded-linux-labs/tinysystem/busybox/.config
```


```
cd $HOME/embedded-linux-labs/tinysystem/busybox/
```

Add the cross-compiler path to the PATH environment variable:
```
export PATH=$HOME/x-tools/arm-training-linux-musleabihf/bin:$PATH
```


```
make menuconfig
```

In `Settings` submenu:
* In `Build static binary (no shared libs)` option, make sure it is ${\color{green}enabled}$.
* In `Cross compiler prefix` option, make sure that is is `arm-linux-`.
* In `Destination path for 'make install'` option, make sure it is `../nfsroot`.

Compile BusyBox:
```
make -j8
```

Install it (this creates a UNIX directory structure with symbolic links to the `busybox` executable):
```
make install
```

`350K`.
```
ls -lh ../nfsroot/bin/busybox
```


```
picocom -b 115200 /dev/ttyACM0
```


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