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

# Start BeagleBone
- Setup debug serial port 
- Insert SD card into BeagleBone Black
- Poweroff
- Press S2 Button
- PowerOn
- After 5 seconds release S2 Button
We can see the beaglebone start properly
![image](https://github.com/cu-ecen-aeld/final-project-123zmz123/assets/16858675/f34175ba-2907-4f1c-8a5d-0b687d167bb2)
![image](https://github.com/cu-ecen-aeld/final-project-123zmz123/assets/16858675/f5887868-9a76-4d70-86c9-564b21b52adb)

# update the beaglebone kernel to SD card
- download the linux code from beaglebone foundation
- git checkout 4.19.94-ti-r42
- make ARCH=arm distclean
- make ARCH=arm bb.org_defconfig
- make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- uImage dtbs LOADADDR=0x80008000 -j10
- make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf-  modules  -j10
- sudo make ARCH=arm  modules_install
- mv /media/zmz/BOOT/uImage /media/zmz/BOOT/uImage.bk
- cp ./arch/arm/boot/uImage /media/zmz/BOOT
- sudo cp -a /lib/modules/4.19.94 /media/zmz/ROOTFS/lib/modules

Then insert SD card back to board and start the board again

# Compile driver module and test on BBB board
- write the code hellom.c
- edit the Makefile
- make
- scp hello.ko debian@192.168.7.2:/home/debian/drivers
- ssh debian@192.168.7.2
on BBB
sudo insmod hellom.ko
sudo rmmod hellom.ko
demsg | tail
![image](https://github.com/cu-ecen-aeld/final-project-123zmz123/assets/16858675/51cb257c-9d4a-43e4-94e5-3563ccf7f795)

# Update u-boot version for overlay feature
- git clone https://source.denx.de/u-boot/u-boot.git
- git checkout v2019.04
- make ARCH=arm am335x_evm_defconfig
- make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- -j10
- after compile we need copy the generated file u-boot.img and MLO to sd card boot partition