There are seven fields in /etc/fstab

DeviceFile                                   MountPoint      FSType       Options       Kdump     FSCK
/dev/mapper/vg01-lvol02           /home             ext4            defaults          1             2

What is 2& 1 in fsck field at fstab?
1 – For the root filesystem.
2 –  Filesystems will be checked after the root filesystem.