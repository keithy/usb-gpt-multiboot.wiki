> Note: this refers to Booting on an old iMac (oldschool white imac 2006)
 
From the user-interface point of view the whole grub-install process is very broken, because it tends to do things automatically without clear explanation. The command-line interface has options available to disable things, without which it seems pre-disposed to ruin your day; this is arguably the wrong way around. This is made ten times worse, since we users often don't really understand things sufficiently. Add to this that installing distros (ubuntu etc.) from linux live CD's expect you to install a bootloader, and don't provide any option not to, the chances are you will end up cleaning up the mess afterwards.

Macs even old iMacs already contain an EFI based bootloader which appears in response to holding down the option key on boot. Secondly, many are using refind as a bootmanager, which also invokes an EFI based boot. The MBR bootloader is definitely not needed.

However, it appears that the standard `grub-install` process that a linux distribution may perform is likely to install an MBR bootloader, and come with a non-efi (i368pc) version of grub2 in the /boot/grub.

For the target system (in this case the oldschool white imac 2006) an i386-efi edition of grub2 is required to start the linux OS, but without the efi based grub bootloader (if using refind). However grub-install appears unable to provide this, it always wants to provide a bootloader. The only way around this appears to be to fake it until we make it.

```
sudo mkdir /mnt/efi 
sudo mount /dev/sda1 /mnt/efi # Mount the mac's hidden EFI partition

sudo apt-get install grub-efi-ia32-bin # get the 32bit grub2 binaries
sudo grub-install --target=i386-efi \
                  --bootloader-id=boot \ 
                  --no-bootsector \
                  --no-nvram \
                  --efi-directory=/mnt/efi \
                  /dev/sda4 
```
* --no-nvram - do not try and change the nvram confguration
