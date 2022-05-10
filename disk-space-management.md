#### create partition
<pre>
[root@myserver ~]# fdisk /dev/sda
Command (m for help): p
Command (m for help): n
Partition number (1-128, default 1): 1
Do you want to remove the signature? [Y]es/[N]o: Y
Command (m for help): w
</pre>
<details>
<summary>alternative: parted</summary>
<pre>
[root@myserver /sys/block/<u>sda</u>/]# echo "$(( $(cat queue/optimal_io_size) + $(cat alignment_offset) / $(cat queue/physical_block_size)))"      ### start
[root@myserver ~]# parted /dev/sdd
(parted) print                                                                                                                               ### or: unit MB print free
(parted) mklabel msdos
(parted) mkpart primary xfs 512 100%                                                                                                         ### mkpart PART-TYPE [FS-TYPE] START END
                                                                                                                                             ### PART-TYPE = "primary", "extended" or "logical"
                                                                                                                                             ### if not use the echo value as start: 
                                                                                                                                             ### >> Warning: The resulting partition is not properly aligned 
                                                                                                                                             ###    for best performance: 1s % 2048s != 0s
                                                                                                                                             ### end can be number or 100%
(parted) quit                                                                                                                                ### check by lsblk
</pre>
</details>

#### create VG
<pre>
[root@myserver ~]# vgcreate <u>vgname</u> <u>/dev/sda1</u>
</pre>

#### create LV
<pre>
[root@myserver ~]# lvcreate -L <u>100G</u> -n <u>lvname</u> <u>vgname</u>
[root@myserver ~]# lvcreate -l 100%FREE -n <u>lvname</u> <u>vgname</u>
WARNING: xfs signature detected on /dev/vgname/lvname at offset 0. Wipe it? [y/n]: y
  Wiping xfs signature on /dev/vgname/lvname.
  Logical volume "lvname " created.
[root@myserver ~]# mkfs.xfs <u>/dev/mapper/vgname-lvname</u>
[root@myserver ~]# mkdir <u>/mountfolder</u>
[root@myserver ~]# mount <u>/dev/mapper/vgname-lvname</u> <u>/mountfolder</u>
[root@myserver ~]# vi /etc/fstab
<i><u>/dev/mapper/vgname-lvname</u>  <u>/mountfolder</u>  xfs  defaults  0 0</i>
</pre>

#### extend LV
<pre>
[root@myserver ~]# lvextend -L +<u>150G</u> <u>/dev/mapper/vgname-lvname</u>
  Size of logical volume vgname/lvname changed from 350.00 GiB (89600 extents) to 500.00 GiB (128000 extents).
  Logical volume vgname/lvname successfully resized.
[root@myserver ~]# xfs_growfs /dev/mapper/vgname-lvname 
</pre>

#### remove partition
<pre>
[root@myserver ~]# fdisk -l                                                                  ### check [Disk Flag section >> Type], 
                                                                                             ### which provide hints to know the partition purpose, reference only
[root@myserver ~]# vgreduce vgname <u>/dev/sda2</u>                                                 ### applicable when the partition has extended vg
[root@myserver ~]# vgreduce --removemissing <u>vgname</u>                                           ### applicable when if issue [pvs] and find [unknown]
[root@myserver ~]# fdisk <u>/dev/sdb</u>
Command (m for help): d                                                                      ### check by p
Partition number (1,2, default 2): 2
Command (m for help): w
</pre>

#### remove VG
<pre>
[root@myserver ~]# vgremove <u>/dev/vgname</u>
  Volume group "vgname" successfully removed
</pre>

#### remove LV
* unmount folder
<pre>
[root@myserver ~]# umount <u>/mountfolder</u>                                                       ### check by [df -h]; when target is busy, check if you are inside that folder
[root@myserver ~]# vi /etc/fstab                                                             ### remove entry in startup mount file

[root@myserver ~]# lvchange -an <u>/dev/mapper/vgname-lvname</u>                                    ### deactivate lv, check by [lsblk]
[root@myserver ~]# lvremove <u>/dev/mapper/vgname-lvname</u>
  Logical volume "lvname" successfully removed
</pre>

#### rescan disk size (after enlarged by vmware)
<pre>
[root@myserver ~]# rescan-scsi-bus.sh
[root@myserver ~]# echo 1 > /sys/block/<u>sda</u>/device/rescan
</pre>

#### move partition (pv/vg/lv/mountpoint)
<pre>
[root@myserver ~]# pvmove -n /dev/vgname/lvname <u>/dev/sda3</u> <u>/dev/sdb1</u>                         ### pvmove -n [lv to be moved] [current partition] [destination partition]
</pre>

#### integrate directory back into parent directory
<pre>
[root@myserver ~]# mkdir /home2
[root@myserver ~]# mv /home/* /home2/
[root@myserver ~]# umount -fl /home
[root@myserver ~]# lvremove /dev/<u>vg_home</u>/<u>lv_home</u>
[root@myserver ~]# rm -rf /home
[root@myserver ~]# mv /home2 /home
</pre>

#### extend inode
* insufficient space issue could happen in ext filesystem
* reduce existing file number; or rebuild filesystem to extend inode (harder method)

#### extend swap
<pre>
[root@myserver ~]# swapoff -v <u>/dev/mapper/os-swap</u>
[root@myserver ~]# lvextend -L +10G <u>/dev/mapper/os-swap</u>
[root@myserver ~]# mkswap <u>/dev/os/swap</u>
[root@myserver ~]# swapon -va
</pre>