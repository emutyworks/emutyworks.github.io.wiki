GamePi20, Mini Video Game Console Based on Raspberry Pi Zero.

* [Official](https://www.waveshare.com/gamepi20.htm)
* [GamePi20 Wiki](https://www.waveshare.com/wiki/GamePi20)

<a href="https://twitter.com/emutyworks/status/1375465272119717888"><img src="https://pbs.twimg.com/media/ExahiYSVIAM357K?format=jpg&name=small" height="320"></a>  

# How to setup
## Install RetroPie

1. Get [Raspberry Pi Zero W](https://www.raspberrypi.org/products/raspberry-pi-zero-w/).  
*The Raspberry Pi Zero W extends the Pi Zero family and comes with added wireless LAN and Bluetooth connectivity.  
*[Requires 40-pin GPIO header](http://linuxgizmos.com/raspberry-pi-zero-wh-adds-40-pin-gpio-header-to-zero-w/).

2. Download [Pre-configured Images: Retropie v4.7.1](https://www.waveshare.com/wiki/GamePi20) and flash to microSD card.  
[balenaEtcher - Flash OS images to SD cards & USB drives](https://www.balena.io/etcher/)

3. Create the "ssh" file to the boot folder.  
[How to Enable SSH on Raspberry Pi OS Without a Screen](https://howchoo.com/g/ote0ywmzywj/how-to-enable-ssh-on-raspbian-without-a-screen)  

```
[/boot/ssh]
*Create empty file.
```

4. Create the "wpa_supplicant.conf" file to the boot folder.  
[How to Set up WiFi on Your Raspberry Pi Without a Monitor (Headless)](https://howchoo.com/g/ndy1zte2yjn/how-to-set-up-wifi-on-your-raspberry-pi-without-ethernet)  

```
[/boot/wpa_supplicant.conf]
-------------
country=US # Your 2-digit country code
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
network={
    ssid="xxxxxxxxxx"
    psk="xxxxxxxxxx"
    key_mgmt=WPA-PSK
}
-------------
```

5. Insert the SD card and boot Raspberry Pi.
6. Connect to Raspberry Pi with ssh.
7. Expand filesystem.
```
$ sudo raspi-config --expand-rootfs
```

## Assembly
* [GamePi20 Assembly](https://www.waveshare.com/wiki/GamePi20_Assembly)
* [How To Build The GamePi20(YouTube)](https://www.youtube.com/watch?v=VWo0SdAvivg&t=300s)  
