RetroPie allows you to turn your Raspberry Pi, ODroid C1/C2, or PC into a retro-gaming machine. 

* [Official](https://retropie.org.uk/)
* [RetroPie Docs](https://retropie.org.uk/docs/)

## Launch Game Boy emulator
* [First Installation](https://retropie.org.uk/docs/First-Installation/)
* [Emulators/Game Boy](https://retropie.org.uk/docs/Game-Boy/)
```
1. Uploading ROM file.
/home/pi/RetroPie/roms/gb
*If the ROM file does not exist in this folder, the emulator will not appear in the menu.

2. Restart EmulationStation.

3. Select EmulationStation Menu.
```  
<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Wiki/RetroPie/EmulationStation-menu.jpg" width="400">  

[Retroflag GPi CASE](https://github.com/emutyworks/emutyworks.github.io/wiki/Retroflag)

## Memo
* Bluetooth
```
bluetoothctl
scan on
scan off
pair <mac address>
trust <mac address> 
```