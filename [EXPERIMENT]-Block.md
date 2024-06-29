```
~# cat /proc/filesystems 
```

```
sudo umount /dev/sdb*
```

```
sudo parted /dev/sdb
```

```
(parted) mkpart rootfs 131072s 147455s
```

```
(parted) mkpart data 147456s 100%
```

```
(parted) print
```

```
(parted) quit
```

```
sudo mkfs.ext4 -L data -E nodiscard /dev/sdb6
```

```
sudo sync
sudo umount /dev/sdb*
sudo eject /dev/sdb
```

```
~# cat /proc/partitions
```

```
sudo apt install squashfs-tools
```

```
cd $HOME/esps_ws/tinysystem/
```

```
sudo mksquashfs nfsroot nfsroot.sqfs
```

```
sudo umount /dev/sdb*
```

```
sudo dd if=nfsroot.sqfs of=/dev/sdb5 bs=1M conv=fdatasync
```

```
sudo sync
sudo umount /dev/sdb*
sudo eject /dev/sdb
```

```
sudo mount -t ext4 /dev/sdb6 /mnt/usbkey
ls /mnt/usbkey/
```

```
```

```
```

```
```

```
```

```
```

```
```

```
```

```
```