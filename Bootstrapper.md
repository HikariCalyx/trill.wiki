So your phone can run Trill, but you don't have a PC to download BNLC from Steam?

I have created a Bootstrapper to allow you download BNLC without a PC in an easier way.

> Note: Although the Bootstrapper runs on regular Windows PC, we still recommend you to use official Steam App instead on regular Windows PC.

Before you use it, [make sure you have bought BNLC on Steam](https://store.steampowered.com/sub/821963/), otherwise it will not download.

## Quick Method
This method is recommended for newcomers. [We assume you already installed Winlator and Trill can show Welcome screen.](https://github.com/HikariCalyx/trill/wiki/Android-ARM64-devices)
1. Download the Bootstrapper from here: https://github.com/HikariCalyx/BNLC_Bootstrapper/releases/latest

2. Open the Winlator container, and open BNLC_Bootstrapper.exe from Drive D.
<img width="960" height="460" alt="image" src="https://github.com/user-attachments/assets/d0b47bfd-942d-4480-8e5b-65cede8dd91f" />

3. At this point, we strongly recommend you use Split mode and run Steam Mobile App at same time - if your Steam Mobile App is installed on the same device with Winlator running.
<img width="460" height="960" alt="image" src="https://github.com/user-attachments/assets/73bf12fe-6cd8-456e-b0c6-e55ede092686" />

4. Input your Steam username and password inside of the Bootstrapper, and click "Install" button.

5. Wait a minute to let it update itself, then login to your account. If you have turned on Steam Guard, please grant login request on the Steam Mobile App.

6. Soon it will automatically download BNLC from Steam to your Android device. Once download completes, close both Command Prompt window and Bootstrapper.

7. Trill should be able to detect your BNLC installation now.

## Manual Method
This method is for those who don't trust the Bootstrapper. [We assume you already installed Winlator and Trill can show Welcome screen.](https://github.com/HikariCalyx/trill/wiki/Android-ARM64-devices)
1. Download SteamCMD for Windows from Valve Software Developers website: https://developer.valvesoftware.com/wiki/SteamCMD

You can choose to download from the web browser on your Android device, then extract the zip package and get the steamcmd.exe. Make sure the extracted SteamCMD is placed at a directory inside of Download directory of your device's internal storage, so the entire Download directory wouldn't be messed up. We assume it's placed at steamcmd directory (`/storage/emulated/0/Download/steamcmd/steamcmd.exe`).

2. Use an text editor to create a script named `script.txt`, and save it under Download directory of your device's internal storage.
```
@ShutdownOnFailedCommand 1
@NoPromptForPassword 0
login <your_steam_username> <your_steam_password>
app_update 1798010 validate
app_update 1798020 validate
quit
```
Note you'll need to replace both `<your_steam_username>` and `<your_steam_password>` into your actual username and password.

3. Open the configured Container, and open Command Prompt from the Start Menu.

4. At this point, we strongly recommend you use Split mode and run Steam Mobile App at same time - if your Steam Mobile App is installed on the same device with Winlator running.

5. Execute following commands:
```batch
cd /d D:\steamcmd
steamcmd +runscript script.txt
```

6. Wait a minute to let it update itself, then login to your account. If you have turned on Steam Guard, please grant login request on the Steam Mobile App.
> If login fails, make sure you have provided correct login credentials.

7. Soon it will automatically download BNLC from Steam to your Android device. Once download completes, it will quit automatically.
> If download fails, make sure you have really bought this game from Steam.

8. Execute this command to register the steamCMD directory as the Steam installation Path:
```batch
reg add "HKLM\Software\Wow6432Node\Valve\Steam" /v "InstallPath" /t REG_SZ /d "D:\\steamcmd" /f
```

9. After that, Trill should be able to detect your BNLC installation.