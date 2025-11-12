Since Valve doesn't provide either Steam or SteamCMD on Linux ARM platforms, it's difficult to download Mega Man Battle Network Legacy Collection from Steam directly, then getting loaded by Trill on these platforms. Instead, you have to extract ROM images from legally purchased game.

The easiest way of getting game ROM images legally is, extract from Mega Man Battle Network Legacy Collection copy you purchased on Steam. However, getting ROM image for _Rockman EXE 4.5 - Real Operation_ requires you to dump your legally owned game cartridge, which is not covered here.

## Extract from Steam copy
1. On a platform that supported by Steam, [buy and download this game.](https://store.steampowered.com/sub/821963/) If you're not using Windows, you may need to enable Proton in game preferences to allow the game being downloaded. 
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

1. If you're using eShop digital download, make sure the game is already purchased and downloaded on your homebrew-enabled Nintendo Switch. If you're using physical cartridge copy, please insert it to your homebrew-enabled Nintendo Switch. Using game copies obtained from sources other than forementioned sources are considered piracy, which is not condoned by Trill.
2. Download [JKSV](https://github.com/J-D-K/JKSV/releases/latest) and copy JKSV.nro into "switch" folder of SD card.
3. Please use title takeover mode to open either Volume 1 or Volume 2. By default you should open the game, and hold [RB] button before loading screen appears.
4. Homebrew menu should appear right after loading screen ends. You can now release [RB] button and open JKSV here.
5. Scroll down and choose "Extras" - "Mount Process RomFS".
6. Scroll down to folders listed below, enter it, find the file you'd like to extract, press [X] button then choose "Copy to SDMC", and confirm copy. To rename files you have copied to your SD card, press [RT] button, browse to the file you have extracted, then press [X] button and choose "Rename" here. You can switch back to RomFS by pressing [LT] button.

### Volume 1
| RomFS Folder Name  | File You need to extract | Which Game                                              |
|--------------------|--------------------------|---------------------------------------------------------|
| exe1               | rom.srl                  | Battle Network Rockman EXE (Japanese)                   |
| exe1               | rom_e.srl                | Mega Man Battle Network (English US)                    |
| exe2j              | rom.srl                  | Battle Network Rockman EXE 2 (Japanese)                 |
| exe2j              | rom_e.srl                | Mega Man Battle Network 2 (English US)                  |
| exe3               | rom.srl                  | Battle Network Rockman EXE 3 (Japanese)                 |
| exe3               | rom_e.srl                | Mega Man Battle Network 3 - White Version (English US)  |
| exe3b              | rom_b.srl                | Battle Network Rockman EXE 3 Black (Japanese)           |
| exe3b              | rom_b_e.srl              | Mega Man Battle Network 3 - Blue Version (English US)   |

### Volume 2
| RomFS Folder Name  | File You need to extract | Which Game                                              |
|--------------------|--------------------------|---------------------------------------------------------|
| exe4               | rom.srl                  | Rockman EXE 4 - Tournament Red Sun (Japanese)           |
| exe4               | rom_e.srl                | Mega Man Battle Network 4 Red Sun (English US)          |
| exe4b              | rom_b.srl                | Rockman EXE 4 - Tournament Blue Moon (Japanese)         |
| exe4b              | rom_b_e.srl              | Mega Man Battle Network 4 Blue Moon (English US)        |
| exe5               | rom.srl                  | Rockman EXE 5 - Team of Blues (Japanese)                |
| exe5               | rom_e.srl                | Mega Man Battle Network 5 - Team Protoman (English US)  |
| exe5k              | rom_k.srl                | Rockman EXE 5 - Team of Colonel (Japanese)              |
| exe5k              | rom_k_e.srl              | Mega Man Battle Network 5 - Team Colonel (English US)   |
| exe6               | rom.srl                  | Rockman EXE 6 - Dennoujuu Greiga (Japanese)             |
| exe6               | rom_e.srl                | Mega Man Battle Network 6 - Cybeast Gregar (English US) |
| exe6f              | rom_f.srl                | Rockman EXE 6 - Dennoujuu Faltzer (Japanese)            |
| exe6f              | rom_f_e.srl              | Mega Man Battle Network 6 - Cybeast Falzar (English US) |

7. To change to another volume, you can press [Home] button then [X] to close the entire JKSV, and repeat Step 3-6.
8. Copy your extracted ROM images to Trill user directory, by default it should be:
```
~/Documents/Trill/roms/
```

9. Now enjoy the NetBattle.

## FAQ

- Q1: Can I just use the backup from my game cartridge?
    - A1: Yes, but you may want to patch them with patches provided here if they cannot be recognized by Tango/Trill: https://github.com/tangobattle/rom-patches