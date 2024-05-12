```
cd $HOME/esps_ws/tinysystem/
```

```
cat $HOME/esps_ws/kernel/linux/.config | grep CONFIG_DEVTMPFS_MOUNT
```

```
mkdir nfsroot nfsroot/dev/
```

```
sudo apt install nfs-kernel-server
```

```
sudo nano /etc/exports
```

```
/home/tin/esps_ws/tinysystem/nfsroot 192.168.0.104(rw,no_root_squash,no_subtree_check)
```

```
sudo exportfs -r
```

```
STM32MP> setenv bootargs ${bootargs} root=/dev/nfs ip=192.168.0.104 nfsroot=192.168.0.102:/home/tin/esps_ws/tinysystem/nfsroot,nfsvers=3,tcp rw
```

```
STM32MP> saveenv
```

```
cd $HOME/esps_ws/tinysystem/
git clone https://git.busybox.net/busybox
cd busybox/
git checkout 1_36_stable
```

```
export PATH=$HOME/x-tools/arm-homemade-linux-musleabihf/bin:$PATH
export ARCH=arm
export CROSS_COMPILE=arm-linux-
```

```
make defconfig
```

```
make menuconfig
```

Enter `Settings` submenu
* look for `Destination path for 'make install'`, modify it to be `/home/tin/esps_ws/tinysystem/nfsroot`
* look for `Build static binary (no shared libs)`, enable it.
* look for `Cross compiler prefix`, modify it to be `arm-linux-`

Exit and Save.

```
make 
```

```
make install
```

```
ls -lh $HOME/esps_ws/tinysystem/nfsroot/bin/busybox 
```

```
cd $HOME/esps_ws/tinysystem/nfsroot
```

```
mkdir proc sys etc
```

```
sudo nano etc/inittab
```

```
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
ttySTM0::askfirst:-/bin/sh

# Stuff to do when restarting the init process
::restart:/sbin/init

# Stuff to do before rebooting
::ctrlaltdel:/sbin/reboot
::shutdown:/bin/umount -a -r
::shutdown:/sbin/swapoff -a
```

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
mount -t debugfs debugfs /sys/kernel/debug/
```

```
sudo chmod +x etc/init.d/rcS
```

```
~# cat sys/kernel/debug/devices_deferred
```

```
mkdir lib
```

```
sudo cp $HOME/x-tools/arm-homemade-linux-musleabihf/arm-homemade-linux-musleabihf/sysroot/lib/ld-musl-armhf.so.1 lib/
```

```
ls lib
```

```
cd $HOME/esps_ws/tinysystem/busybox
```

```
make menuconfig
```

Enter `Settings` submenu
* look for `Build static binary (no shared libs)`, disable it.

```
make
```

```
make install
```

```
ls -lh $HOME/esps_ws/tinysystem/nfsroot/bin/busybox 
```

```
cd $HOME/esps_ws/kernel/linux/
```

```
export PATH=$HOME/x-tools/arm-homemade-linux-musleabihf/bin:$PATH
```

```
export ARCH=arm
export CROSS_COMPILE=arm-linux-
```

```
make INSTALL_MOD_PATH=$HOME/esps_ws/tinysystem/nfsroot/ modules_install
```