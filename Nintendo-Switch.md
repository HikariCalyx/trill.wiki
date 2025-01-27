With maintainers from Switchroot team's effort, it's now possible to run Tango ARM64 on Linux that running on Nintendo Switch. With some minor issues, which will be addressed below.

## Install Linux
For running Tango on Switch, you should install Ubuntu 22.04 or newer OS. [How to install it is covered by Switchroot wiki.](https://wiki.switchroot.org/wiki)

## Install Tango
Tango installation is pretty straightforward. Just [download the "tango-aarch64-linux.AppImage" from releases page](https://github.com/HikariCalyx/trill/releases/latest) and run it.

## Tips of operating Tango on Switch
1. We don't recommend you to input code on Switch directly. Instead, you can roll a random code and send to your opponent.
2. When the Netbattle begins, you can press [Screenshot] button to temporarily disable mouse pointer so your Netbattle won't be interrupted by mouse pointer.
3. To close the game session, press [Screenshot] button, then press [X] button and tap [End Game] on screen.
4. [You can follow this guide](https://github.com/HikariCalyx/tango/wiki/How-to-get-game-ROM-images-legally#extract-from-nintendo-switch-copy) to extract ROM images from your Switch version of Mega Man Battle Network Legacy Collection copy.

## Known issues
These issues are specific to Nintendo Switch 2017 Erista variant. We're not sure if they can be reproduced on Mariko variants.
- On Ubuntu 22.04 GNOME, Making Tango running on fullscreen will cause Tango becoming unresponsive. To revert it, tap "Fullscreen" checkbox again. This issue doesn't exist in Kubuntu 24.04 build.
- The framerate is significantly lower than [[Raspberry Pi]], but still playable. Tango performs better in Kubuntu 24.04 build.