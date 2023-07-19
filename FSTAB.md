There are seven fields in /etc/fstab

DeviceFile                       MountPoint        FSType           Options       Kdump          FSCK
/dev/mapper/vg01-lvol02           /home             ext4            defaults          1             2

/etc/fstab


• The first field (device)
corresponds to the device name. If you have plugged in an external device and confused about the device name, you need to use [dmesg](https://linuxopsys.com/topics/dmesg-command-in-linux) or ‘tail –f /var/log/messages’ to find the device name. For SCSI hard disks, devices will be names like /dev/sda (first drive), /dev/sdb (second drive). You may also use UUID for the specific disk or partition.

• The second field (mounting_directory)
mentions the mount point on which the device needs to be mounted. This directory should exist. That is, you need to create the directory before using mount command.

• Third field (filesystem_type)
is the filesystem type. The various important file system types are,

- ext2 and ext3: Commonly all latest Linux partitions are Ext3. Ext3 is a newer filesystem type that differs from Ext2 in that it's journaled, meaning that if you turn the computer off without properly shutting down, you shouldn't lose any data and your system shouldn't spend ages doing filesystem checks the next time you boot up.

- reiserfs - ReiserFS is a journaled filesystem, but it's much more advanced than Ext3. Many Linux distros (including SuSE) have started using ReiserFS as their default filesystem for Linux partitions.

- Swap- The filesystem type "swap" is used in your swap partitions.

- vfat and ntfs : The USB stick is most likely formatted as Vfat (more widely known as FAT32). The Windows partitions are probably either Vfat or NTFS.

- ISO 9660 – This is a common format that target Compact Discs, DVDs and Blu-ray discs.

- Auto- The option "auto" simply means that the filesystem type is detected automatically. Normally floppy or CDROMs will be given this option as their filesystem type may vary.

• The fourth field (options)
Describes the mount options. There are few number of mount options available. We will go through the important options that a server admin should be aware of.

- auto and noauto : auto specifies that the device/partition should be automatically mounted on boot time and ‘noauto’ specifies that the device should be explicitly mounted. When you execute ‘mount –a’ all partition that has ‘auto’ value set will get mounted automatically. The root partitions should have the ‘auto’ option set so that the partition will get mounted automatically.

- exec and noexec : The option ‘exec’ specifies that the files residing in that device will be able to execute and ‘noexec’ remove the execute feature. The partitions which are intended to keep non executable files like /var or /tmp can have noexec feature enabled for better security.

- user and nouser : The ‘user’ option specifies that the users will be able to mount the partitions and ‘nouser’ specifies that only root user can mount any partitions. The ‘user’ option should be set for devices like ‘floppy or cdrom’ so that the users will be able to mount the device rather than being root.
- ro and rw : The option ‘ro’ specifies that the filesystem should be mounted as read-only and the option ‘rw’ enables read-write.

- sync and async – This specifies how the input and output to the filesystem should be done. sync means it should be done synchronously. That is, when you copy a file to the floppy, the changes are physically written to the floppy at the same time you issue the copy command. For ‘async’, the changes will be written only at the time of unmounting the floppy.

- suid / nosuid – The option ‘suid’ permit the operation of suid, and sgid bits and the option ‘nosuid’ block the operation of suid and sgid bits.

- Defaults - The normal default for Ext3 file systems is equivalent to rw,suid,dev,exec,auto,nouser,async(no acl support).

• The fifth field (dump)
Specifies the option that need to be used by the dump (backup utility) program. If the value is set to 0, then the partition is excluded from taking backup and if the option is a nonzero value, the filesystem will be backed up.

• The sixth field (fsck)
1 – For the root filesystem.
2 –  Filesystems will be checked after the root filesystem.
   this will happen if we reach maximum mount counts or maximum number of days count ...but not for each reboot
   and incase if we dont put 2 option fsck will not perform even we number of days or mount count
   
   above all if we need to force fsck after next reboot , we need create => /forcefsck

