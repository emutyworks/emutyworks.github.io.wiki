DevTerm R-01: The world's first 64-bit RISC-V portable terminal.

* [Shop](https://www.clockworkpi.com/product-page/devterm-kit-r01)
* [Forum](https://forum.clockworkpi.com/)
* [Discord](https://discord.com/invite/XKGGkPM)
* [Clockwork OS download](http://dl.clockworkpi.com/)

## Create OS image from scratch
* [Create DevTerm R01 OS image from scratch](https://github.com/clockworkpi/DevTerm/wiki/Create-DevTerm-R01-OS-image-from-scratch)
* [Architectures/RISC-V/Allwinner](https://fedoraproject.org/wiki/Architectures/RISC-V/Allwinner)
* [Windows Subsystem for Linux Installation Guide for Windows 10](https://docs.microsoft.com/en-us/windows/wsl/install-win10)   
[Ubuntu 20.04.4 LTS](https://apps.microsoft.com/store/detail/ubuntu-20044-lts/9MTTCL66CPXJ)

```
**This is not yet complete. I will update soon.

- Installing WSL2 and Ubuntu.
- Prepare
$ sudo apt update
$ sudo apt install gcc-riscv64-linux-gnu binutils-riscv64-linux-gnu
$ sudo apt install qemu-user-static
$ sudo apt install flex
$ sudo apt install libncurses5-dev libncursesw5-dev
$ sudo apt install swig
$ sudo apt install python3-dev libssl-dev

- SPL(Boot0)
$ git clone https://github.com/smaeul/sun20i_d1_spl
$ pushd sun20i_d1_spl
$ git checkout origin/mainline
$ make CROSS_COMPILE=riscv64-linux-gnu- p=sun20iw1p1 mmc
$ popd

$ pushd sun20i_d1_spl
$ sudo dd if=nboot/boot0_sdcard_sun20iw1p1.bin of=/dev/sdX bs=512 seek=16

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
$ popd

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