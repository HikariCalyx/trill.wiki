With maintainers from Switchroot team's effort, it's now possible to run Trill ARM64 on Linux that running on Nintendo Switch.

## Install Linux
For running Trill on Switch, you should install any Linux distro on this device. [How to install it is covered by Switchroot wiki.](https://wiki.switchroot.org/wiki)

It's now possible to run on Ubuntu 18.04.

## Install Trill
Trill installation is pretty straightforward. Just [download the "trill-aarch64-linux.AppImage" from releases page](https://github.com/HikariCalyx/trill/releases/latest) and run it.

If you're running Ubuntu 18.04, then you should use trill-aarch64-linux_ubuntu18.04.AppImage instead.

## Tips of operating Trill on Switch
1. We don't recommend you to input code on Switch directly. Instead, you can roll a random code and send to your opponent.
2. When the Netbattle begins, you can press [Screenshot] button to temporarily disable mouse pointer so your Netbattle won't be interrupted by mouse pointer.
3. To close the game session, press [Screenshot] button, then press [X] button and tap [End Game] on screen.
4. [You can follow this guide](https://github.com/HikariCalyx/tango/wiki/How-to-get-game-ROM-images-legally#extract-from-nintendo-switch-copy) to extract ROM images from your Switch version of Mega Man Battle Network Legacy Collection copy.

## Known issues
These issues are specific to Nintendo Switch 2017 Erista variant. We're not sure if they can be reproduced on Mariko variants.
- On Ubuntu 18.04, making Trill running on fullscreen will cause Trill becoming unstable during running game. We recommend you to run it on maximized windowed mode instead.
- On Ubuntu 22.04 GNOME, Making Trill running on fullscreen will cause Trill becoming unresponsive. To revert it, tap "Fullscreen" checkbox again. This issue doesn't exist in Kubuntu 24.04 build.
- On Ubuntu 22.04 or newer, the framerate is significantly lower than [[Raspberry Pi]], but still playable. 
    - Ubuntu 18.04 is the only version that supports GPU acceleration on Nintendo Switch.
    - If you prefer newer version, trill performs better in Kubuntu 24.04 build.