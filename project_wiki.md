# Setup the SD card
- install gparted in app store
- insert SD card
- use gparted to setup 2 partition on SD card
> 1st size=256M filesystem=FAT16 label=BOOT flag=boot,lba

> 2nd size=remaining space filesystem=EXT4 label=ROOTFS

