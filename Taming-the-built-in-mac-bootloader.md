## Booting on the iMac (oldschool white imac 2006)

Taming the built in bootloader (the one that kicks in when you hold the option key down on restarting) to boot other things. 

The 'built-in' firmware bootloader looks for hfs+ and fat partitions, displaying the icons of those volumes for the user to choose. These icons can be changed in Finder's get-info panel for each volume (.VolumeIcon.icns file); The names are provided by the file `/System/Library/CoreServices/SystemVersion.plist`. If a Hybrid MBR is present on the disk, and any of its 4 partitions is flagged as bootable, it puts up an additional "Windows" option (with a generic HDD disk icon), and offers to boot from that disk. This will work if there is an MBR bootloader present (such as grub). 

For an internal disk, it is probably best to remove any hybrid MBR if present. This can be done using `sudo gdisk \dev\sda` using the options "x,n,w". However if you are dual booting make sure that your other systems are not relying on it. In other words, the standard grub-install process that a linux distribution may perform is likely to install an MBR bootloader, and an i386pc edition of grub2, which refind describes as a "legacy-boot". What you require is an i386-efi edition of grub2, and NO efi based grub bootloader (if using refind), however grub-install appears unable to provide this, it always wants to  

## Refind
In order to boot to the [refind bootloader](http://www.rodsbooks.com/refind/): Create a small hfs+ partition (~100Mb), and using the `./install-refind --ownhfs /dev/sdaX` also adds the refind option to the StartUp manager. A custom icon can be placed in the volume (.VolumeIcon.icns), and a custom `SystemVersion.plist` added .

![Refind Icon](https://raw.githubusercontent.com/pradyumnasagar/tux4ubuntu/master/tux-refind-theme/icons/os_refind.png)

## Other Customisations

The Apple boot logo is `/System/Library/CoreServices/BootLogo.png`, and there you will also find `DefaultDesktop.jpg`, and SystemVersion.plist.

And not forgetting `sudo nvram SystemAudioVolume=%80`
## Useful References
* https://askubuntu.com/questions/831161/dual-booting-os-x-or-macos-with-linux-without-refind
* https://www.howtogeek.com/260693/how-to-disable-the-boot-sound-or-startup-chime-on-a-mac/