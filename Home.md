Welcome to the xiaomi-360-1080p-hacks wiki!

Flash layout:

0x000000000000-0x000000050000 : "BOOT"
size= 0x50000
uboot partition

0x000000050000-0x000000260000 : "KERNEL"
size= 0x210000
kernel.img partition

0x000000260000-0x0000009b0000 : "ROOTFS"
size = 0x750000
squashfs rootfs

0x0000009b0000-0x000000fe0000 : "DATA"
size= 0x630000
jffs2 data partition

0x000000fe0000-0x000000ff0000 : "CONFIG"
size= 0x10000

0x000000ff0000-0x000001000000 : "FACTORY"
size= 0x10000


Manually flashing the tf_recovery.img from sd-card:

`fatload mmc 0:1 0x21000000 tf_recovery.img.bak`
`sf probe`
`sf erase 0x50000 0xf90000`
`sf write 0x21000000 0x50000 0xf90000`
`reset`


