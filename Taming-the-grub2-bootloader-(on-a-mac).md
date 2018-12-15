> Note: this refers to Booting on an old iMac (oldschool white imac 2006)

## Debugging the boot process 

It is invaluable to know that the boot process log, which flys by, can be viewed at your leisure:
```
less /var/log/boot.log
```
* [grub-install](https://github.com/keithy/usb-gpt-multiboot/wiki/grub-install)

## Looks like EFI booting on a iMac 5,1 is never expected to work!

* https://bugs.freedesktop.org/show_bug.cgi?id=26891
* https://cognitumtech.wordpress.com/2017/11/29/the-imac-51-part-2/