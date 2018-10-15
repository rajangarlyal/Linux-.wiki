# LVM:  
LVM is used to provide a flexible storage solution in a server. It is a very useful technique which gives administrator a freedom of managing storage is a easy manner.

 # Preparing the Physical Device:

- We will use fdisk /dev/vda command to create the partition.
- Now we will create the partition by pressing n then press enter, enter, enter, t and then w to save at the prompt.
- Create a Physical Volume:
- pvcreate /dev/vdb1
- Create a Volume group:
- vgcreate student /dev/vdb1
This command will create a volume group student. Volume group is only created in case there is no Volume group or you need to use a new logical volume.

- Now we will create a logical volume, using lvcreate command. From the available space in the physical memory.
- lvcreate -n alex -L 2G student
- Here -n stands for name and alex is the name of the LV, -L stands for the size of LV and 2G describes the size, whereas student is the volume group to which the LV is added

- Next step is to tell the system, that what will be the file system of the volume we have just created. To do so we will make use of mkfs command.
- mkfs -t xfs /dev/student/alex
- Now we will mount the LV onto a directory, to do this first of all we need to make a directory using mkdir command or we can simply make use of default directory /mnt.
- mkdir /P1
- mount /dev/student/alex /P1
- Now to make this LV available even after system reboots we need to make an entry for our LV in /etc/fstab so that system knows that this LV is needed to be auto mounted every time system reboots. To do this we will open /etc/fstab using vi editor and add following lines:
- /dev/student/alex /P1 xfs defaults 1 2
- Save and exit using wq!
- Now we will mount the logical volume, using mount -av command.
- Use df -h to check .

### PV - Physical Volume.
### VG - Volume Group
### PE - Physical Extend 
### PVS - Physical Volume Scan
### pvdisplay - To display long physical volume .

