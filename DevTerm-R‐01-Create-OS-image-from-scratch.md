[[DevTerm R‐01]]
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
$ sudo apt install make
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
$ tools/mkimage -T sunxi_toc1 -d toc1.cfg u-boot.toc1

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

$ sudo losetup --show -f -P disk.img
----------
/dev/loop6
----------
$ sudo mkfs.vfat /dev/loop6p2
$ sudo mkfs.ext4 /dev/loop6p3
$ sudo mkfs.ext4 /dev/loop6p4

- Download this file
ubuntu-21.04-preinstalled-server-riscv64+unmatched_rootfs.tar.bz2
https://mega.nz/file/IQFlWZKL#_ERlz3GXoUgxsIoaLHK8oQ2A6SNFcHhZpS2tF3N6RaQ
ubuntu_2104_devterm_d1_boot.tar.bz2
https://mega.nz/file/NEsV1SRQ#FexV7wJhiUQKLcfBol4bB5m8UsX1O5qWet8geONclY4
ubuntu_2104_devterm_d1_EFI.tar.bz2
https://mega.nz/file/kNUBRBIB#NsPzKTDWbfBSTth7-eVz9gPjeaEdYnP7PfuYGz28cOk

- Make alpha os image
$ sudo losetup --show -f -P disk.img
----------
/dev/loop8
----------
$ sudo mkdir -p /mnt/p2 /mnt/p3 /mnt/p4
$ sudo mount /dev/loop8p2 /mnt/p2
$ sudo mount /dev/loop8p3 /mnt/p3
$ sudo mount /dev/loop8p4 /mnt/p4
$ sudo tar xpjfv ubuntu_2104_devterm_d1_EFI.tar.bz2 -C /mnt/p2
$ sudo tar xpjfv ubuntu_2104_devterm_d1_boot.tar.bz2 -C /mnt/p3
$ sudo tar xpjfv ubuntu-21.04-preinstalled-server-riscv64+unmatched_rootfs.tar.bz2 -C /mnt/p4

- Chroot part
$ sudo mount /dev/loop8p3 /mnt/p4/boot
$ cd /mnt/p4
$ sudo mount --bind /dev dev/
$ sudo mount --bind /sys sys/
$ sudo mount --bind /proc proc/
$ sudo mount --bind /dev/pts dev/pts
$ sudo chroot .

$ touch /etc/cloud/cloud-init.disabled
$ apt remove update-notifier-common
$ apt-get update && apt-get purge needrestart

$ vi /etc/apt/sources.list
----------
**replace all "hirsute" to "devel"
----------
$ apt update
$ apt-get dist-upgrade

$ apt update
$ apt install mesa-utils libgl1-mesa-glx libglx-mesa0 libgles2-mesa libegl-mesa0
$ apt install xterm cmus alsamixergui qutebrowser elinks vim emacs tilde bc gnuplot dosbox chocolate-doom gimp xfig xpdf xaos x11-apps gkrellm imagemagick inkscape
$ apt remove multipath-tools

$ useradd -m cpi
$ usermod -a -G adm,dialout,cdrom,floppy,sudo,audio,dip,video,plugdev,netdev,lxd,pulse,pulse-access cpi
```