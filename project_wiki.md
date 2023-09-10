# Setup the SD card
- install gparted in app store
- insert SD card
- use gparted to setup 2 partition on SD card
> 1st size=256M filesystem=FAT16 label=BOOT flag=boot,lba

> 2nd size=remaining space filesystem=EXT4 label=ROOTFS

# Setup the ROOTFS and BOOT 
- copy the boot image folder to mounted file system BOOT
> cp -a * /media/zmz/BOOT
- copy the official debian image to ROOTFS
> unxz bone-debian-10.3-iot-armhf-2020-04-06-4gb.img.xz
> right click the un-compress img file and use mount manager to mount
> cd /media/zmz/rootfs
> cp -a * /media /media/zmz/ROOTFS

 