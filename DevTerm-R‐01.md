DevTerm R-01: The world's first 64-bit RISC-V portable terminal.

* [Shop](https://www.clockworkpi.com/product-page/devterm-kit-r01)
* [Forum](https://forum.clockworkpi.com/)
* [Discord](https://discord.com/invite/XKGGkPM)
* [Clockwork OS download](http://dl.clockworkpi.com/)

## Create OS image from scratch
* [Create DevTerm R01 OS image from scratch](https://github.com/clockworkpi/DevTerm/wiki/Create-DevTerm-R01-OS-image-from-scratch)
* [Architectures/RISC-V/Allwinner](https://fedoraproject.org/wiki/Architectures/RISC-V/Allwinner)

**This procedure was done with "Raspberry Pi 3B + SSD + Ubuntu Server 22.04 LTS".  
<a href="https://twitter.com/emutyworks/status/1397814780904103940"><img src="https://pbs.twimg.com/media/E2YJE7cVoAojOiN?format=jpg&name=small" width="400"></a>  
```
**This is not yet complete. I will update soon.

- Prepare
$ sudo apt update
$ sudo apt install gcc-riscv64-linux-gnu binutils-riscv64-linux-gnu
$ sudo apt install qemu-user-static
$ sudo apt install build-essential
$ sudo apt install bison flex
$ sudo apt install libncurses5-dev libncursesw5-dev
$ sudo apt install swig
$ sudo apt install python3-dev libssl-dev

- SPL(Boot0)
$ git clone https://github.com/smaeul/sun20i_d1_spl
$ pushd sun20i_d1_spl
$ git checkout origin/mainline
$ make CROSS_COMPILE=riscv64-linux-gnu- p=sun20iw1p1 mmc

- Flash to SD card
$ sudo fdisk -l
$ sudo dd if=nboot/boot0_sdcard_sun20iw1p1.bin of=/dev/sdc1 bs=512 seek=16
$ popd

- OpenSBI
$ git clone https://github.com/tekkamanninja/opensbi -b allwinner_d1
$ pushd opensbi
$ CROSS_COMPILE=riscv64-linux-gnu- PLATFORM=generic FW_PIC=y BUILD_INFO=y make
$ popd

- U-boot
$ git clone https://github.com/tekkamanninja/u-boot -b allwinner_d1
$ pushd u-boot
$ make CROSS_COMPILE=riscv64-linux-gnu- ARCH=riscv nezha_defconfig
$ make CROSS_COMPILE=riscv64-linux-gnu- ARCH=riscv menuconfig
----------
Deveice Drivers --->
  MMC Host controller Support  --->
    [*] Poll for broken card detection case
----------
$ make CROSS_COMPILE=riscv64-linux-gnu- ARCH=riscv u-boot.bin u-boot.dtb

- Build u-boot.toc1
$ vi toc1.cfg
----------
[opensbi]
file = fw_dynamic.bin
addr = 0x40000000
[dtb]
file = u-boot.dtb
addr = 0x44000000
[u-boot]
file = u-boot.bin
addr = 0x4a000000
----------
$ cp ../opensbi/build/platform/generic/firmware/fw_dynamic.bin .
$ tools/mkimage -T sunxi_toc1 -d toc1.cfg  u-boot.toc1

- Flash u-boot.toc1 to SD card
$ sudo dd if=u-boot.toc1 of=/dev/sdc1 bs=512 seek=32800
$ popd

- Create disk image file
$ MEGA=16777216
$ dd if=/dev/zero bs=$MEGA count=1024 of=disk.img
$ echo -e "o\nn\np\n2\n69632\n319487\nn\np\n3\n319488\n1320959\nn\np\n4\n1320960\n\n\nt\n2\nc\na\n3\n\nw" | fdisk disk.img
$ fdisk -l disk.img
----------
Device     Boot   Start      End  Sectors  Size Id Type
disk.img2         69632   319487   249856  122M  c W95 FAT32 (LBA)
disk.img3  *     319488  1320959  1001472  489M 83 Linux
disk.img4       1320960 33554431 32233472 15.4G 83 Linux
----------

$ sudo losetup --show -f -P disk.img #/dev/loop3
$ sudo mkfs.vfat /dev/loop3p2
$ sudo mkfs.ext4 /dev/loop3p3
$ sudo mkfs.ext4 /dev/loop3p4
```

## Assembly
<a target="_blank" href="https://twitter.com/emutyworks/status/1535428526735650816"><img src="https://pbs.twimg.com/media/FU7v9KPVUAEE0Aq?format=jpg&name=small" width="400"></a>  
I started assembling DevTerm R-01 :D  
<a target="_blank" href="https://twitter.com/emutyworks/status/1537890049349787648"><img src="https://pbs.twimg.com/media/FVeu2U2aAAEqkzM?format=jpg&name=small" width="400"></a>  
<a target="_blank" href="https://twitter.com/emutyworks/status/1537903924812054529"><img src="https://pbs.twimg.com/media/FVe7d7QaIAEnhWs?format=jpg&name=small" width="400"></a>  
Assembly completed :D  
<a target="_blank" href="https://twitter.com/emutyworks/status/1537921391299018752"><img src="https://pbs.twimg.com/media/FVfLWsPaAAAUdtP?format=jpg&name=small" width="400"></a>  
<a target="_blank" href="https://twitter.com/emutyworks/status/1539912027610554375"><img src="https://pbs.twimg.com/media/FV7dV0UUAAAAojG?format=jpg&name=small" width="400"></a>  
<a target="_blank" href="https://twitter.com/emutyworks/status/1538099007574056960"><img src="https://pbs.twimg.com/media/FVhsyN5UsAAYRLi?format=jpg&name=small" width="400"></a>  

## Tools
* [balenaEtcher](https://www.balena.io/etcher/)  
Flash OS images to SD cards & USB drives, safely and easily.
* [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/)  
A Windows tool for writing images to USB sticks or SD/CF cards.