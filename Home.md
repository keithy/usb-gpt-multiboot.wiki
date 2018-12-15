Rationale: Would like to have multi-bootable usb-stick that supports old white iMacs (circa 2006). Having successfully run Elementary OS (Juno) proves that there is life in the old iMacs yet. A secondary aim is to make the stick as useful as possible.
## BUT IT CANT BE DONE!
According to [this post](https://cognitumtech.wordpress.com/2017/11/29/the-imac-51-part-2/) this is the wrong tree to bark up.

## Plan B
We are stuck using BIOS booting mode whether we like it or not. So, boot into grub2 in the EFI partition (ironic I know, but it isn't really used for anything much), and configure grub2 to find iso disk images and other installations on USB sticks offering a menu to boot from.


***


Our first starting point is a well explained scripted approach in this post: https://ubuntuforums.org/showthread.php?t=2259682&p=13302278#post13302278 (FYI. We are using Elementary OS 5.0, a child of Ubuntu, to work in.)

* [Partitioning the USB Stick](https://github.com/keithy/usb-gpt-multiboot/wiki/Partitioning+the+USB+Stick)
* [Installing Grub Bootloader](https://github.com/keithy/usb-gpt-multiboot/wiki/Installing+Grub+Bootloader)
* Manually Add ISO Boot Images to the USB Stick
* [Generate Grub Menu's](https://github.com/keithy/usb-gpt-multiboot/wiki/Generate+Grub+Menus)

### Reference:
* https://truthseekers.io/everything-you-need-to-know-to-dual-boot-uefi-gpt-bios-mbr-partitions-swap-space-and-more/