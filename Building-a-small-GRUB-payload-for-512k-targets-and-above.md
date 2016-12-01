This page describes how you can make a GRUB payload small enough to fit 512kB targets.

### First, get the latest GRUB from GNU Savannah and compile it

```
git clone git://git.savannah.gnu.org/grub.git
cd grub
make clean
./autogen.sh
./configure --with-platform=coreboot
make
```

### Once it's compiled, make a payload containing the useful modules

```
make default_payload.elf
        pkgdatadir=. ./grub-mkstandalone --grub-mkimage=./grub-mkimage -O i386-coreboot -o default_payload.elf --modules='affs afs ahci all_video ata at_keyboard bfs btrfs cbfs cmosdump cmostest cpio cpio_be cryptodisk disk diskfilter ehci exfat ext2 fat gfxterm_background hdparm hfs hfsplus iso9660 jfs jpeg keystatus minix minix2 minix2_be minix3 minix3_be minix_be nativedisk newc nilfs2 ntfs odc ohci part_gpt part_msdos pata play png probe reiserfs romfs sfs squash4 syslinuxcfg testload testspeed udf ufs1 ufs1_be ufs2 uhci usb_keyboard usbms usbserial_ftdi usbserial_pl2303 usbserial_usbdebug usbtest videoinfo videotest xfs zfs' --install-modules='cbls cbmemc cbtime chain configfile date datetime echo eval gzio halt help hexdump iorw linux linux16 ls lsacpi lsmmap lspci memrw minicmd multiboot normal pcidump reboot regexp search serial setpci test time' --fonts= --themes= --locales= -d grub-core/ /boot/grub/grub.cfg=./coreboot.cfg
```

### Optionally, add keymaps

Simply append this at the end of the previous command:
`/boot/grub/layouts/usdvorak.gkb=./usdvorak.gkb /boot/grub/layouts/usqwerty.gkb=./usqwerty.gkb`

Make sure the keymaps are present in the `pkgdatadir`, which is the root of the git directory in this example.


### Optionally, add fonts

Simply append this at the end of the previous command:
`/dejavusansmono.pf2=./dejavusansmono.pf2`

Make sure the fonts are present in the `pkgdatadir`, which is the root of the git directory in this example.


# Add the payload to your coreboot.rom

Move the `default_payload.elf` to your coreboot working directory. Rename it to `payload.elf` and run `make menuconfig`. Navigate to _Payload ---> Add a payload_ and select _An ELF executable payload_. The Payload path and filename would simply be `payload.elf` then.


## Add a grub.cfg

This payload expects an `/etc/grub.cfg` file in the coreboot filesystem. Add this with cbfstool:

`cbfstool coreboot.rom add -n etc/grub.cfg -f etc/grub.cfg -t raw`

You can find an example grub.cfg for ich7 targets [here](https://github.com/librecore-org/librecore/wiki/grub.cfg-for-ich7-targets).