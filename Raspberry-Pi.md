## Supported Models

- Raspberry Pi 2 Model B (BCM2836): use ARMv7 build
- Raspberry Pi 3 Model B/B+ (BCM2837): use ARMv7 build
    - This includes CM3.
- Raspberry Pi 4 series (BCM2711)
    - Note, this includes CM4 and Raspberry Pi 400.
    - 1GB RAM variant: use ARMv7 build
    - 2GB, 4GB, 8GB RAM variant: use aarch64 build
* Raspberry Pi 5 series (BCM2712): use aarch64 build
* Any 32-bit x86 platforms that could run Raspberry Pi Desktop, with at least 1GB RAM.

Having at least 2GB RAM is strongly recommended.

Other unlisted Raspberry Pi models are unsupported, including Raspberry Pi 1 series (BCM2835), Raspberry Pi Zero (BCM2835), Zero 2 (BCM2837).

Technically, ARM-based Chromebooks, Microsoft Surface RT and "open source" handheld gaming consoles from brands like Anbernic, MiYoo that can get Linux installed (natively, not Crostini) can also use them.
There's no guarantee of running them on proot based Linux distro on Android devices.

## Operating system

[Raspberry Pi OS](https://www.raspberrypi.com/software/operating-systems/) is guaranteed to work. For devices that recommends ARMv7 build, you should use 32-bit OS. For devices that recommends aarch64 build, you should use 64-bit OS.

## Configure swapfile on 1GB RAM devices
To prevent OoM issue, you should create and enable a swapfile with following commands:
```
sudo fallocate -l 512M ./swapfile
sudo chmod 0600 ./swapfile
sudo mkswap ./swapfile
sudo swapon ./swapfile
```

## Download and Install Tango
1. Please install libfuse2 with following command. It's not installed on Raspberry Pi OS by default.
```bash
sudo apt-get install libfuse2
```

2. Download Tango AppImage here according to the architecture of Raspberry Pi OS you have installed.
https://github.com/HikariCalyx/tango/releases/latest

3. Take the aarch64 build for example, please grant execute permission with following command:
```bash
chmod +x /path/to/tango-aarch64-linux.AppImage
```

4. Now you can run Tango AppImage and enjoy. [For getting game ROM images, please see here.](https://github.com/HikariCalyx/tango/wiki/How-to-get-game-ROM-images-legally)
