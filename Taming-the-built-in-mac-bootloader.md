## Booting on the iMac (oldschool white imac 2006)

Taming the built in bootloader (the one that kicks in when you hold the option key down on restarting) to boot other things. 

The 'built-in' firmware bootloader looks for hfs+ and fat partitions, displaying the icons of those volumes for the user to choose. These icons can be changed in Finder's get-info panel for each volume (.VolumeIcon.icns file). If a Hybrid MBR is present on the disk, and any of its 4 partitions is flagged as bootable, it puts up an additional "Windows" option (with a generic HDD disk icon), and offers to boot from that disk. This will work if there is an MBR bootloader present (such as grub).

For an internal disk, it is probably best to remove any hybrid MBR if present. This can be done using `sudo gdisk \dev\sda` using the options "x,n,w".

In order to boot to the refind bootloader: Create a small hfs+ partition (~100Mb), and using the `./install-refind --ownhfs /dev/sdaX` also adds the refind option to the StartUp manager.  

![Refind Icon](https://raw.githubusercontent.com/pradyumnasagar/tux4ubuntu/master/tux-refind-theme/icons/os_refind.png)

## Useful References
* https://askubuntu.com/questions/831161/dual-booting-os-x-or-macos-with-linux-without-refind