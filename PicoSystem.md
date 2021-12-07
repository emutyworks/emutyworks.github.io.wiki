PicoSystem is a pocket sized handheld games console, built around Raspberry Pi's RP2040 chip (that's the little fella that's the core of a Raspberry Pi Pico).  

* [Shop](https://shop.pimoroni.com/products/picosystem)

## Resources
* [Raspberry Pi Pico SDK Documentation](https://raspberrypi.github.io/pico-sdk-doxygen/index.html)
* [RP2040 Datasheet](https://datasheets.raspberrypi.com/rp2040/rp2040-datasheet.pdf)
* [pico-bootrom](https://github.com/raspberrypi/pico-bootrom)

## Documents
* [Getting started with PicoSystem and C++](https://learn.pimoroni.com/article/getting-started-with-picosystem-and-c++)
* [PicoSystem libraries and examples](https://github.com/pimoroni/picosystem)
* [Program games on the Pimoroni PicoSystem](https://blog.smittytone.net/2021/11/29/program-games-on-the-pimoroni-picosystem/)  
[Phantom Slayer for the Pimoroni PicoSystem](https://github.com/smittytone/pico-system-phantoms)
* [Assembly Language on the Raspberry Pi Pico](https://smist08.wordpress.com/2021/04/16/assembly-language-on-the-raspberry-pi-pico/)
* [Raspberry Pi pico 解析(bootrom)](http://jujurou.blog34.fc2.com/blog-entry-442.html)
* [Programming the Raspberry Pi Pico](https://mjacobson.net/blog/2021-04-pi-pico.html)  
I finally got my hands on a Raspberry Pi Pico, and I wrote an assembly program for it.

## Books
* [RP2040 Assembly Language Programming: ARM Cortex-M0+ on the Raspberry Pi Pico](https://www.amazon.com/dp/B09KKL8VXQ/) | [Sample Code](https://github.com/Apress/RP2040-Assembly-Language-Programming)

# Software Development (C/C++)
* [How to blink an LED with Raspberry Pi Pico in C](https://www.raspberrypi.com/news/how-to-blink-an-led-with-raspberry-pi-pico-in-c/)
* [The C/C++ SDK](https://www.raspberrypi.com/documentation/microcontrollers/c_sdk.html)

## SDK Setup
```
*I built on Ubuntu on WSL2
$ mkdir pico
$ cd pico
$ export SKIP_VSCODE=1
$ export SKIP_UART=1
$ sudo apt update
$ wget -O pico_setup.sh https://rptl.io/pico-setup-script
$ chmod +x pico_setup.sh
$ ./pico_setup.sh

- "CMake Error at examples/breakout_bme688/bme688_parallel.cmake:3"
https://github.com/pimoroni/pimoroni-pico/issues/189
$ git submodule update --init
```