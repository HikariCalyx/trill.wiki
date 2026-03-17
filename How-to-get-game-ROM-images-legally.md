Since Valve doesn't provide either Steam or SteamCMD on Linux ARM platforms, it's difficult to download Mega Man Battle Network Legacy Collection from Steam directly, then getting loaded by Trill on these platforms. Instead, you have to extract ROM images from legally purchased game.

The easiest way of getting game ROM images legally is, extract from Mega Man Battle Network Legacy Collection copy you purchased on Steam. However, getting ROM image for _Rockman EXE 4.5 - Real Operation_ requires you to dump your legally owned game cartridge, which is not covered here.

## Extract from Steam copy (Recommended)
### Quick Method
1. [Buy and download this game](https://store.steampowered.com/sub/821963/) on a platform that supported by Steam. If you're not using Windows, you may need to enable Proton in game preferences to allow the game being downloaded.
> If you don't have any computer, but has [one elligible Android device](https://github.com/HikariCalyx/trill/wiki/Android-ARM64-devices), you may want to use [Steamlator](https://github.com/slaker222/Steamlator/).

2. Download mmbn-srl-extractor from here, and run it:
https://github.com/HikariCalyx/MMBN_Rom_Extractor/releases/latest

Soon it will generate roms.7z at the directory where you run it (in case you run it from Command Prompt) for later use.

### Manual Method
1. [Buy and download this game](https://store.steampowered.com/sub/821963/) on a platform that supported by Steam. If you're not using Windows, you may need to enable Proton in game preferences to allow the game being downloaded.
> If you don't have any computer, but has [one elligible Android device](https://github.com/HikariCalyx/trill/wiki/Android-ARM64-devices), you may want to use [Steamlator](https://github.com/slaker222/Steamlator/).
2. Browse to where you have game downloaded. We assume you're using Windows, by default it should be placed at following directories:

```
C:\Program Files (x86)\Steam\steamapps\common\MegaMan_BattleNetwork_LegacyCollection_Vol1
C:\Program Files (x86)\Steam\steamapps\common\MegaMan_BattleNetwork_LegacyCollection_Vol2
```

For extracting ROM images, please use 7-Zip or it's fork ([we recommend NanaZip](https://apps.microsoft.com/detail/9n8g7tscl18r)) to open following dat files (located at exe\data in respective Volume installation directory) for getting ROM images. You may need to rename these SRL files.

### Volume 1
| Archive Name | File You need to extract | Which Game                                              | Recommended File Name |
|--------------|--------------------------|---------------------------------------------------------|-----------------------|
| exe1.dat     | exe1/rom.srl             | Battle Network Rockman EXE (Japanese)                   | exe1.gba              |
| exe1.dat     | exe1/rom_e.srl           | Mega Man Battle Network (English US)                    | bn1.gba               |
| exe2j.dat    | exe2/rom.srl             | Battle Network Rockman EXE 2 (Japanese)                 | exe2.gba              |
| exe2j.dat    | exe2/rom_e.srl           | Mega Man Battle Network 2 (English US)                  | bn2.gba               |
| exe3.dat     | exe3/rom.srl             | Battle Network Rockman EXE 3 (Japanese)                 | exe3.gba              |
| exe3.dat     | exe3/rom_e.srl           | Mega Man Battle Network 3 - White Version (English US)  | bn3w.gba              |
| exe3b.dat    | exe3/rom_b.srl           | Battle Network Rockman EXE 3 Black (Japanese)           | exe3b.gba             |
| exe3b.dat    | exe3/rom_b_e.srl         | Mega Man Battle Network 3 - Blue Version (English US)   | bn3b.gba              |

### Volume 2
| Archive Name | File You need to extract | Which Game                                              | Recommended File Name |
|--------------|--------------------------|---------------------------------------------------------|-----------------------|
| exe4.dat     | exe4/rom.srl             | Rockman EXE 4 - Tournament Red Sun (Japanese)           | exe4rs.gba            |
| exe4.dat     | exe4/rom_e.srl           | Mega Man Battle Network 4 Red Sun (English US)          | bn4rs.gba             |
| exe4b.dat    | exe4b/rom_b.srl          | Rockman EXE 4 - Tournament Blue Moon (Japanese)         | exe4bm.gba            |
| exe4b.dat    | exe4b/rom_b_e.srl        | Mega Man Battle Network 4 Blue Moon (English US)        | bn4bm.gba             |
| exe5.dat     | exe5/rom.srl             | Rockman EXE 5 - Team of Blues (Japanese)                | exe5tb.gba            |
| exe5.dat     | exe5/rom_e.srl           | Mega Man Battle Network 5 - Team Protoman (English US)  | bn5tp.gba             |
| exe5k.dat    | exe5k/rom_k.srl          | Rockman EXE 5 - Team of Colonel (Japanese)              | exe5tc.gba            |
| exe5k.dat    | exe5k/rom_k_e.srl        | Mega Man Battle Network 5 - Team Colonel (English US)   | bn5tc.gba             |
| exe6.dat     | exe6/rom.srl             | Rockman EXE 6 - Dennoujuu Greiga (Japanese)             | exe6g.gba             |
| exe6.dat     | exe6/rom_e.srl           | Mega Man Battle Network 6 - Cybeast Gregar (English US) | bn6g.gba              |
| exe6f.dat    | exe6f/rom_f.srl          | Rockman EXE 6 - Dennoujuu Faltzer (Japanese)            | exe6f.gba             |
| exe6f.dat    | exe6f/rom_f_e.srl        | Mega Man Battle Network 6 - Cybeast Falzar (English US) | bn6f.gba              |

3. Copy your extracted ROM images to Trill user directory, by default it should be:
```
~/Documents/Trill/roms/
```

Or, you can just pack them into roms.7z for later use.

4. Now enjoy the NetBattle.

## Extract from Nintendo Switch copy
For this you must use a homebrew-enabled Nintendo Switch, i.e. the Switch needs to have [Atmosphere](https://github.com/Atmosphere-NX/Atmosphere/) SysMMC CFW running. How to enable homebrew on Nintendo Switch is not covered here.

> Don't worry, doing this WILL NOT get your Nintendo Switch banned. 
### Quick Method
1. If you're using eShop digital download, make sure the game is already purchased and downloaded on your homebrew-enabled Nintendo Switch. If you're using physical cartridge copy, please insert it to your homebrew-enabled Nintendo Switch. Using Nintendo Switch copies obtained from sources other than forementioned sources are considered piracy, which is not condoned by Trill.

2. Download [bnlc_rom_extractor.nro](https://github.com/HikariCalyx/MMBN_Rom_Extractor/releases/latest) and copy it into "switch" folder of SD card.

3. Please use title takeover mode to open either Volume 1 or Volume 2. By default you should open the game, and hold [R] button before loading screen appears.

4. In Homebrew Menu, choose "Trill's BNLC ROM Extractor".
![2026031714291300-484D4BEAA82EDC3D0BB0642E43FB91E2](https://github.com/user-attachments/assets/22e77c81-f35b-42f0-a8d4-5de51e6fbd10)

5. Wait 20 seconds.

6. Soon you'll see message like this. Press + to Exit the homebrew, press [Home], then [X] to close the Volume you have extracted, then repeat Step 3-5 on another volume.
![2026031714350500-61A4668F783711AA623A1D35892A88E7](https://github.com/user-attachments/assets/bfce15a8-1cc8-4aa3-a1e4-5eb0e63aa959)

7. All extracted ROM images are now placed at trill_roms directory of SD card.

8. Copy your extracted ROM images to Trill user directory, by default it should be:
```
~/Documents/Trill/roms/
```

9. Now enjoy the NetBattle.

### Manual Method

1. If you're using eShop digital download, make sure the game is already purchased and downloaded on your homebrew-enabled Nintendo Switch. If you're using physical cartridge copy, please insert it to your homebrew-enabled Nintendo Switch. Using Nintendo Switch copies obtained from sources other than forementioned sources are considered piracy, which is not condoned by Trill.
2. Download [nxdt_rw_poc.nro](https://github.com/DarkMatterCore/nxdumptool/releases/tag/rewrite-prerelease ) and copy it into "switch" folder of SD card. Then, dump Switch keys.
3. Please use title takeover mode to open any game you have installed. By default you should open the game, and hold [R] button before loading screen appears.
4. Homebrew menu should appear right after loading screen ends. You can now release [RB] button and open nxdt_rw_poc here.
5. Choose "user titles menu", then choose the BNLC games you have installed.
- In case your console language is configured to Japanese where the game name would be displayed totally in gibberish, choose games with following IDs:
    - 010038E016264000 - BNLC Volume 1
    - 0100734016266000 - BNLC Volume 2

6. Choose "nca / nca fs dump options" - "dump base application", then choose "Program #0" - "FS section #2: RomFS" - browse nca fs section.
7. Browse to the RomFS Folder Name, and choose the SRL file, then press [A] to dump. You can dump other files with same methods.

### Volume 1
| RomFS Folder Name  | File You need to extract | Which Game                                              |
|--------------------|--------------------------|---------------------------------------------------------|
| exe1               | rom.srl                  | Battle Network Rockman EXE (Japanese)                   |
| exe1               | rom_e.srl                | Mega Man Battle Network (English US)                    |
| exe2j              | rom.srl                  | Battle Network Rockman EXE 2 (Japanese)                 |
| exe2j              | rom_e.srl                | Mega Man Battle Network 2 (English US)                  |
| exe3               | rom.srl                  | Battle Network Rockman EXE 3 (Japanese)                 |
| exe3               | rom_e.srl                | Mega Man Battle Network 3 - White Version (English US)  |
| exe3               | rom_b.srl                | Battle Network Rockman EXE 3 Black (Japanese)           |
| exe3               | rom_b_e.srl              | Mega Man Battle Network 3 - Blue Version (English US)   |

### Volume 2
| RomFS Folder Name  | File You need to extract | Which Game                                              |
|--------------------|--------------------------|---------------------------------------------------------|
| exe4               | rom.srl                  | Rockman EXE 4 - Tournament Red Sun (Japanese)           |
| exe4               | rom_e.srl                | Mega Man Battle Network 4 Red Sun (English US)          |
| exe4               | rom_b.srl                | Rockman EXE 4 - Tournament Blue Moon (Japanese)         |
| exe4               | rom_b_e.srl              | Mega Man Battle Network 4 Blue Moon (English US)        |
| exe5               | rom.srl                  | Rockman EXE 5 - Team of Blues (Japanese)                |
| exe5               | rom_e.srl                | Mega Man Battle Network 5 - Team Protoman (English US)  |
| exe5               | rom_k.srl                | Rockman EXE 5 - Team of Colonel (Japanese)              |
| exe5               | rom_k_e.srl              | Mega Man Battle Network 5 - Team Colonel (English US)   |
| exe6               | rom.srl                  | Rockman EXE 6 - Dennoujuu Greiga (Japanese)             |
| exe6               | rom_e.srl                | Mega Man Battle Network 6 - Cybeast Gregar (English US) |
| exe6               | rom_f.srl                | Rockman EXE 6 - Dennoujuu Faltzer (Japanese)            |
| exe6               | rom_f_e.srl              | Mega Man Battle Network 6 - Cybeast Falzar (English US) |

8. To change to another volume, you can keep pressing [B] back to the game list, choose another Volume, and repeat Step 6-7.
9. Dumped game will be placed at following directory of SD card:
```
/nxdt_rw_poc/NCA FS/User/Extracted/MEGAMAN BATTLE NETWORK LEGACY COLLECTION Vol.1 1.0.3 [010038E016264800][v196608][UPD]/Program #0/1/
/nxdt_rw_poc/NCA FS/User/Extracted/MEGAMAN BATTLE NETWORK LEGACY COLLECTION Vol.2 1.0.4 [0100734016266800][v262144][UPD]/Program #0/1/
```
Note the game name inside of the directory name may be displayed differently in other languages, just ensure the ID is identical as above.

10. Copy your extracted ROM images to Trill user directory, by default it should be:
```
~/Documents/Trill/roms/
```

11. Now enjoy the NetBattle.

## FAQ

- Q1: Can I just use the backup from my game cartridge or previously released Wii U VC version?
    - A1: Yes, but you may want to patch them with patches provided here if they cannot be recognized by Tango/Trill: https://github.com/tangobattle/rom-patches