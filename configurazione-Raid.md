log of roy's commands

df
blkid
df -h
cat /proc/mdstat
mkdir /mnt/md2
mount -t auto /dev/md127 /mnt/mn2
mount -t auto /dev/md127 /mnt/md2
btrfs balance start -dconvert=raid1 -mconvert=raid1 /
df -h
df
btrfs fi df /
btrfs filesystem usage /
blkid
yast
# I dont know yet what was done in Yast
btrfs device add /dev/sdb3 /
screen -dRR btrfs

#screen data
Data,RAID1: Size:4.00GiB, Used:2.43GiB (60.83%)
   /dev/sda4       4.00GiB
   /dev/sdb3       4.00GiB

Metadata,RAID1: Size:3.00GiB, Used:77.55MiB (2.52%)
   /dev/sda4       3.00GiB
   /dev/sdb3       3.00GiB

System,RAID1: Size:32.00MiB, Used:16.00KiB (0.05%)
   /dev/sda4      32.00MiB
   /dev/sdb3      32.00MiB

Unallocated:
   /dev/sda4     437.09GiB
   /dev/sdb3     438.60GiB
