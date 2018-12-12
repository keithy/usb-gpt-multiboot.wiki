Rationale: Wanting to have multi-bootable usb-stick that supports old white iMacs (circa 2006). Having successfully run Elementary OS (Juno) proves that there is life in the old iMacs yet. A secondary aim is to make the stick as useful as possible.

Our first starting point is a well explained scripted approach in this post: https://ubuntuforums.org/showthread.php?t=2259682&p=13302278#post13302278 (FYI. We are using Elementary OS 5.0, a child of Ubuntu, to work in.)

Running the above script, the first step is a manual partition of the target drive, and the original script suggests an msdos partition scheme. Since these old iMacs will only boot from a USB stick with a GPT partition table we set about learning too much about hybrid MBR/GPT formatting schemes: https://www.rodsbooks.com/gdisk/hybrid.html

Our chosen scheme is to format the disk with a main fat32 partition for the bootloaders and all of the content, a second fat32 partition for LiveCD persistance, an hfs+ partition that can boot to a Snow Leopard installer CD and a 300Mb hfs+ partition for the "refind" bootloader. If the refind bootloader is available in that partition (installed with the --own-hfs option) then the MacOS System Startup selecting tool will be able to select and remember this option. 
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
   3        45623296        59959295   6.8 GiB     AF00  SNOWLEOPARD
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