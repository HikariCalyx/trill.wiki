With maintainers from Switchroot team's effort, it's now possible to run Trill ARM64 on Linux that running on Nintendo Switch.

## Supported Model
All Nintendo Switch 1 variants. Nintendo Switch 2 is unsupported.
* If you're using a model that's not vulnerable from Fusée Gelée (including Mariko enhanced model, Lite, OLED), a modchip is required. Note that we never condone piracy in any case.
* The SD card must be formatted to FAT32. exFAT cannot be used.
* Trill does not have an homebrew app that's designed to run on CFW based on HorizonOS yet.

## Install Linux
To install Linux, follow the guide on Switchroot wiki here: https://wiki.switchroot.org/wiki/linux/linux-distributions

You may choose any version of Linux distro available on Switchroot, but only Ubuntu 18.04 provides proper GPU acceleration. For your convenience, it's recommended to configure the login method to automatic and configure a simple password.

## Install Trill
To Download Trill, visit here: https://github.com/HikariCalyx/trill/releases/latest

If you're using Ubuntu 18.04, you should use the Ubuntu 18.04 special version available (trill-aarch64-linux_ubuntu18.04.AppImage) from GitHub Releases page.

## Create Desktop Shortcut
Create a file named trill.desktop on Desktop directory with any of your favorite method:
```
/home/username/Desktop/trill.desktop
```

Then input the content below. Replace the username below with your actual user name since it does not support `~` symbol as substitute.
```ini
[Desktop Entry]
Type=Application
Name=Trill
Icon=/home/username/Downloads/squashfs-root/trill.png
Exec=/home/username/Downloads/trill-aarch64-linux_ubuntu18.04.AppImage
Categories=Game;
Terminal=false
```

The trill.png icon can be extracted from the AppImage with this command:
```bash
cd ~/Downloads/
chmod +x trill-aarch64-linux_ubuntu18.04.AppImage
./trill-aarch64-linux_ubuntu18.04.AppImage --appimage-extract
```

Then give the trill.desktop execute permission from properties, or use this command:
```
# Replace the username below with your actual user name
chmod +x /home/username/Desktop/trill.desktop
```

If you did it correctly, the Trill icon should appear on Desktop.

## Obtain ROM images
[If you have purchased Mega Man Battle Network Legacy Collection on Nintendo Switch, you can extract ROM images with this guide.](https://github.com/HikariCalyx/tango/wiki/How-to-get-game-ROM-images-legally#extract-from-nintendo-switch-copy)
You can copy obtained ROM images to `~/Documents/Trill/roms`.

## Tips of operating Trill on Switch
1. To open virtual keyboard, tap Link code text box on screen, then press [+] button to turn on on screen keyboard. The on screen keyboard will not appear when Trill is running on full screen. 
2. When the Netbattle begins, you can press [Screenshot] button to temporarily disable mouse pointer so your Netbattle won't be interrupted by mouse pointer.
3. To close the game session, press [Screenshot] button, then press [X] button and tap [End Game] on screen.

## Known issues
These issues are specific to Nintendo Switch 2017 Erista variant. We're not sure if they can be reproduced on Mariko variants.
- On Ubuntu 18.04, if you make Trill running on fullscreen, turning on on screen keyboard, or toggle volume will cause Trill freeze then crashes itself. It's not recommended to run Trill on fullscreen. If you have to for any reason (like, running on Switch OLED to prevent burn in), then you should adjust volume before playing.
As workaround, you can suppress Notifications with following command:
```bash
sudo mv /usr/share/dbus-1/services/org.freedesktop.Notifications.service \
        /usr/share/dbus-1/services/org.freedesktop.Notifications.service.disabled
```
- On Ubuntu 22.04 GNOME, making Trill running on fullscreen will cause Trill becoming unresponsive. To revert it, tap "Fullscreen" checkbox again. This issue doesn't exist in Kubuntu 24.04 build.
- On Ubuntu 22.04 or newer, the framerate is significantly lower than running on Ubuntu 18.04, due to Ubuntu 18.04 is the only version that supports GPU acceleration on Nintendo Switch.