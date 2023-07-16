Definations:
------------
1) Any process whose execution is completed but still resides in the process table is called zombie process. (kill -s SIGCHLD pid.
2) An Orphan Process is a process that has lost its parent process.
3)  Once we press the power button.
    - systems goes to POST( Powen on self test).
	- then the BIOD identifies the boot disk and loads the GRUB locatd in the MBR.
	- Grub loads the spalsh image and grub.config files on to the screen.
	- Base on grub menu configuraion kernel selection will happen.
	- Kernel loads in to the memory and with thr help of initramfs it mounts the root FS and starts the systemd service.
    - then systemd services starts the services based on the target configured.
4) NFS is network file system , which we can mount access the file system via network .
                               -  we can use the file systems across multiple servers for sharing the data.
		
5) With the help of run levels we can control the differnt functionalities of Linux servers.	
6) With the help of grep we can search perticular string or pattern in file or output.
7) With the help of sed we can seach the string/pattern and replace it with the desired string/pattern.
8) Linux kernel is the heart of the operating system, which acts as a bridge between software and hardware.
9) Systems libraries are small programs through which user programs will access kernel features.
10) Bash is a linx shell through which users can interact wiht the operating system.
11) swap is an extension of physical memory located on harddisk , which helps krnel to move out the in active pages frohysical memory when there is high memory demand.
12) Environmenet variables are dynamic values set for utilizing for perticular interaction.
13) Inode is a data structure , which holds the information about files, like Ownership, permissions, and the locations of actual data.
14) Process is the random number assigned by the linux kernel for the running instance of perticular program.
15) LVM is the logical volume manager , with that we can mange the disk and file system activities dynamically without downtime.
16) umask is user defined mask whith that we can cotrol the default permissions for the files and directories created by the user
17) df heps to get the file system usage details.
18) du helps to find the size of files and directories.

Performence
iscsi/SAN
life cycle management
package management
vulnarability management	
superblock
netstat -rn
lsof
kernel modules
ulimits
LD_LIBRARY_PATH
SNMP/POP3
dns mask

Anna Alix

dmsetup ls
dmsetup table lv

~~echo "- - -" > /sys/class/scsi_host/host0/scan ~~
path grouping policy - round-robin / multibus

