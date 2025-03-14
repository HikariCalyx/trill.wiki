## Introduction
Anbernic released many Allwinner H700 based handheld consoles, some of them mimic design of original GBA hardware, most notably RG35XX SP and RG34XX. The stock OS is actually Ubuntu 22.04.

## Tested Models
- Anbernic RG35XX SP
- Anbernic RG34XX

### Untested Models that should work
- Anbernic RG28XX
- Anbernic RG35XX H
- Anbernic RG35XX PLUS
- Anbernic RG40XX H
- Anbernic RG Cube XX (Not be confused with RG Cube running Android)

## Getting Started
Currently you have to prepare an external keyboard and mouse (can be connected via either Bluetooth or USB-C) for better operation, since Trill is not optimized for handheld consoles without touch screen yet when this page is published.

1. Please enable SSH on these handheld consoles. We recommend you use this individual OS image.
https://github.com/cbepx-me/Anbernic-H700-RG-xx-StockOS-Modification/releases/latest
2. Connect your handheld console to Wi-Fi, and change the lock screen timeout to never (important).
3. Connect to your console with SSH:
```
# Assuming IP address of your console is 192.168.5.207
# Password is root
ssh root@192.168.5.207
```
4. You might have noticed that internal language of shell is Chinese. You can change it to your preferred language if you need:
```
dpkg-reconfigure locales
```
5. You'll need to install following components:
```
apt-get update
apt-get install unclutter xorg libfuse2 libxkbcommon-x11-0 mesa* --install-recommends
xdg-user-dirs-update
echo startx /root/trill.sh > /mnt/mmc/Roms/APPS/0-Trill.sh
reboot
```
6. Connect to console via SSH again after reboot.
7. Transfer trill-aarch64-linux.AppImage to "root" directory via SFTP or any method you prefer, then grant execute permission on it.
https://github.com/HikariCalyx/trill/releases/download/latest/trill-aarch64-linux.AppImage
```
# Assuming it's placed at "root" directory
chmod +x /root/trill-aarch64-linux.AppImage
```
8. Create a bash script named trill.sh, then grant execute permission:
```
#!/bin/bash

SWAPF=/mnt/data/swapfile
if [ -f $SWAPF ]; then
    fallocate -l 1G $SWAPF
    chmod 0600 $SWAPF
    mkswap $SWAPF
fi
swapon $SWAPF

export SDL_GAMECONTROLLERCONFIG="19000000010000000100000000010000,ANBERNIC-keys,a:b0,b:b1,x:b3,y:b2,back:b8,guide:b6,start:b7,leftshoulder:b4,rightshoulder:b5,dpup:h0.1,dpleft:h0.8,dpdown:h0.4,dpright:h0.2,leftx:a0,lefty:a1,lefttrigger:b9,righttrigger:b10,platform:Linux"
export SDL_JOYSTICK_DEVICE="/dev/input/js0"

echo 2 > /sys/class/power_supply/axp2202-battery/nds_pwrkey
/roms/ports/PortMaster/gptokeyb xbox360 -1 & /root/trill-aarch64-linux.AppImage
echo 0 > /sys/class/power_supply/axp2202-battery/nds_pwrkey
```
9. Now run tango via "App Center" - "Apps" - "TF-1".
10. Please use your external mouse to finish setup wizard.
11. transfer game ROM images with SFTP or any method you like to `/root/Documents/Trill/roms/` (assuming English). [You can learn how to get game ROM images here](https://github.com/HikariCalyx/trill/wiki/How-to-get-game-ROM-images-legally).
12. (Optional) Transfer your save data with SFTP or any method you like to `/root/Documents/Trill/saves/` (assuming English).
13. Finish welcome screen with your external keyboard and mouse. You may want to remap your controllers in Options - Input.
14. You can choose your preferred save data like you've used to on Desktop, then send pair code to other players and enjoy netbattling. (You'll have to use your external keyboard and mouse for now).
15. Next time when you want to run Trill, you only need to run it via "App Center" - "Apps" - "TF-1".

## Known issues
- Doing this will break RetroArch feature inside of OS. Therefore, we recommend you to do this with another SD card.
- Keyboard input is unusable. For now you must edit /root/.config/trill/config.json manually. To exit Trill. execute `pkill trill`.
- Swapfile must be enabled to prevent out of memory issue.
- It's barely playable, but the framerate is pretty low due to lack of optimization.

## Demonstration
https://www.youtube.com/watch?v=2kpmTrBX148