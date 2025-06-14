For historical reason, there are lots of cheap 32-bit x86 PCs you can find in the wild, especially Atom-based Netbooks and tablets. Usually these devices are unable to install 64bit Windows, and it's pretty difficult to find a Linux distro that works nicely on them.

Which is the reason why I released 32-bit x86 (aka i686) Trill.

## System Requirements

- CPU: Any x86 processors released since 2003. Must have PAE, NX, SSE2 support covered. If it supports running 64bit OS then you probably wouldn't read this. 
- RAM: 1GB or greater
- Disk Space: 15GB or greater
- OS: Windows 7 ([under certain conditions, see here](https://github.com/HikariCalyx/trill/wiki/Windows-7)) or newer

Trill will not run on a PC without PAE, NX, SSE2 instructions. (e.g. Pentium III)

![trill_win7_p3tualatin](https://github.com/user-attachments/assets/8b619a32-9de6-4b13-bf15-db7745ee9be1)

You don't really need to use Windows 10 for this usage. On many Atom Netbooks and tablets, Windows 8.1 with all of ProvisionedAppxPackage removed runs better than Windows 7 or 10.

## Get Started
1. Please download and install Trill from here:
https://github.com/HikariCalyx/trill/releases/latest

1. Follow this procedure to get game ROM images:
https://github.com/HikariCalyx/trill/wiki/How-to-get-game-ROM-images-legally

1. Copy game ROM images according to guidance in Trill, then enjoy NetBattling.

## What if I want to export the gameplay procedure to MP4?
You can transfer the tangoreplay file to your modern hardware and export the video. You really should not give your old PC too much pressure. Or, ask your opponent to export the video.

## FAQ
- Q1: Can I get Trill for 32-bit Linux?
    - A1: Sure, but it's pretty difficult to use, see https://github.com/tangobattle/tango/issues/187
- Q2: Can I just run Steam on these old PCs?
    - A2: Maybe, but BNLC is only targeted to 64-bit Windows, and Steam will not allow you download 64-bit games on PCs that unable to run 64-bit programs.
- Q3: Can I use [OneCore API](https://github.com/Skulltrail192/One-Core-API-Binaries) to run Trill on Windows XP?
    - A3: Yes, with following issues. First 2 are likely related to winsock2 API:
         - The update check must be disabled manually under `%AppData%\Trill\config\config.json`: `"enable_updater": false`.
         - Matchmaking server cannot be connected.
         - You have to run the Installer every time. The program located at `%USERPROFILE%\Local Settings\Application Data\Trill\Trill.exe` cannot be run for some reason.

![image](https://github.com/user-attachments/assets/960eb529-d167-49a1-87de-a7b519fbf9a0)
