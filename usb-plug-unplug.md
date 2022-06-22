<pre>
[root@myserver~]# fdisk -l
[root@myserver~]# yum list ntfs-3g
[root@myserver~]# yum install ntfs-3g
[root@myserver~]# mount -t ntfs <u>/dev/sdbz1</u> <u>/mnt/usb</u>

[root@myserver~]# umount <u>/dev/sdbz1</u>
**if prompt resource is busy, please confirm you are not locating at the mount folder
[root@myserver~]# udisksctl power-off -b <u>/dev/sdbz</u>
</pre>