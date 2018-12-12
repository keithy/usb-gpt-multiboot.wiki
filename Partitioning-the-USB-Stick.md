Looking through the `mk-grub-n-iso` script, the first step is a manual partition of the target drive, and the original script curiously suggests an msdos partition scheme. Since these old iMacs will only boot from a USB stick with a GPT partition table we set about learning too much about hybrid MBR/GPT formatting schemes: https://www.rodsbooks.com/gdisk/hybrid.html

Our chosen scheme (for a 32Gb USB 3 stick) is to format the disk as follows:

1. MAIN - fat32 partition for the bootloaders and all of the content (size of individual files is limited to 4Gb).
2. PERSIST - A second fat32 partition for LiveCD persistance
3. MACOSINST - an hfs+ partition that can boot to a Mac OS X installer.
4. REFIND - 50Mb hfs+ partition for the "refind" bootloader. 

If the refind bootloader is available in the REFIND partition (installed with the --own-hfs option) then the MacOS System Startup preference pane will be able to select and remember this option; starting with the option key pressed will also offer refind as an option.
```
sudo sudo apt-get install hfsprogs # Needed to add hfs capabilities to gparted
```
Here goes:

1. Using gparted, partition our USB pendrive to use a GPT partitioning scheme.
2. Make the first partition filling most of the drive
3. Make a second hfs+ (small ~300Mb) partition at the end of the drive.
4. (Optional) make an hfs+ partition for the Snow Leopard install DVD (best MacOS for white imacs)

The result
```
Number  Start (sector)    End (sector)  Size       Code  Name
   1            2048        39479295   18.8 GiB    0700  MAIN
   2        39479296        45623295   2.9 GiB     0700  PERSIST
   3        45623296        59959295   6.8 GiB     AF00  MACOSINST
   4        59959296        60061695   50.0 MiB    AF00  REFIND
```
Thinking Hybrid MBR: https://www.rodsbooks.com/gdisk/hybrid.html

1. Using GPT fdisk aka. gdisk, selected 1,2, and 4 for Hybridisation
2. Answered yes to `Place EFI GPT (0xEE) partition first in MBR (good for GRUB)? (Y/N): Y`
3. Accepted defaults to all other questions.
```
Number  Boot  Start Sector   End Sector   Status      Code
   1                     1         2047   primary     0xEE
   2      *           2048     39479295   primary     0x07
   3              39479296     45623295   primary     0x07
   4              59959296     60061695   primary     0xAF
```

The result can be exported via `sudo gdisk /dev/sdb` option "b", and imported via options, "r,l". In this instance the file is saved as `sdb-32Gb.gpt` for recreating/repairing a 32Gb USB Stick.
