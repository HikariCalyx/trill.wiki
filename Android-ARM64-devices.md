This section introduces how to run Trill on Android devices with Winlator.

We're looking for experienced developers for porting this app to native APK. For now, you'll have to utilize Winlator for running Trill.

## Prerequisites
Your Android device needs to have ARM64 support (arm32-binder64, i.e. 32-bit OS on 64-bit processor cannot be used) and as powerful enough as possible, otherwise Trill will not run, or the game will run slowly. As of writing, it's tested on following devices:
- Motorola edge 60 pro (Android 16, with MediaTek Dimensity 8350 Extreme), Vortek (Universal)
- Redmi K20 Pro / Xiaomi 9T Pro (Android 15, with Qualcomm Snapdragon 855), Turnip (Adreno)
- Nokia X100 (Android 11, with Qualcomm Snapdragon 480), Turnip (Adreno)
- AllDoCube iPlay 20 T1011 (Android 10, with Unisoc SC9863A), VirGL (Universal)
- Lenovo Tab M10 Plus TB125FU (Android 13, with MediaTek Helio G80), VirGL (Universal)

Chromebooks may work, but we strongly recommend you use Linux version instead.

## Get Started

### Download Trill for Windows installer
You can download from here: https://github.com/HikariCalyx/trill/releases/latest
Either trill-i686-windows.exe or trill-x86_64-windows.exe can be used.

Make sure it's downloaded to Download directory of your device's storage. (a.k.a. `/storage/emulated/0/Download/`)

### Transfer game ROM image to your device

[To learn how to obtain ROM image, see here.](https://github.com/HikariCalyx/trill/wiki/How-to-get-game-ROM-images-legally)

Make sure they're copied to Download directory of your device's storage. (a.k.a. `/storage/emulated/0/Download/`)

You may place them to a separated subdirectory for better management. If you have preconfigured save data, copy them to same location as well.

### Install Winlator and create container
You can download latest Winlator from here: https://github.com/brunodev85/winlator/releases

Before you create Container, head over to left hamburger menu, choose Settings, and change Box64 preset to "Performance".

When creating Container, you can adjust the screen resolution according to the spec of your device. Ideally the height should be divisible by 160, including: 854x480, 1280x800, 1920x1080, 2560x1440. During first run, we do not recommend you use extremely high resolution especially when you're doing it on a phone - you can change it to higher resolution later. If you're not sure, choose 854x480.

However, you'll need to change Graphics Driver according to your device's processor. Sometimes the default Vortek (Universal) doesn't work, and in this case you'll have to change the Graphics Driver. If your device has Qualcomm processor, choose "Turnip (Adreno)". Otherwise, choose "VirGL (Universal)". When using VirGL, you cannot run Trill at full screen mode or it will randomly show black screen.

### Install Trill
In case you haven't used Winlator - the entire screen is a huge touchpad. Use your finger swipe the screen for moving the mouse, and double tap Drive D, then open the Trill installer you downloaded before by double tapping on it. Once Trill installed, it will show Welcome Screen when you have Graphics Driver correctly configured.

You can copy GBA rom images and your save data in Welcome screen from Drive D to container's Documents/Trill/roms and Documents/Trill/saves directory.

Then, you can change Trill's language, and define a name by tap back (or swipe from edge if you're using gestured navigation), and get virtual keyboard to input name.

If Trill crashes immediately, or shows black screen, please exit container and change Graphics Driver, then try to run again.

### Configure touch controller
If you prefer your own gamepad, see below.

You can download pre-configured file from here: https://raw.githubusercontent.com/HikariCalyx/tango-matchmaking-server/main/Virtual%20Gamepad%20GBA.icp
Then, head to Input Controls from left hamburger menu, tap Import Profile - Open File, and choose the icp file you downloaded.

When you have it properly imported, head to Shortcuts from left hamburger menu, tap the 3 dots under Trill icon, choose "Settings", swipe to "ADVANCED", and change the Profile to "Virtual Gamepad GBA". And finally, tap OK below. 

### Configure your own Gamepad
You can use any controller that can be connected to your Android device. Skip this section if you don't have one.

Once connected, head to Input Controls from left hamburger menu, tap the Add (+) button on the right to create a new profile, and give it a fancy name.

Next, tap your own Gamepad listed below, and do key mapping as follows. To do that, press one button on your gamepad, and choose where it should be mapped to. My suggestion is:

| Gamepad Button      | Location | Mapped Function |
|---------------------|----------|-----------------|
| D-Pad Up            | Keyboard | UP              |
| D-Pad Down          | Keyboard | DOWN            |
| D-Pad Left          | Keyboard | LEFT            |
| D-Pad Right         | Keyboard | RIGHT           |
| L-Joystick Up       | Keyboard | UP              |
| L-Joystick Down     | Keyboard | DOWN            |
| L-Joystick Left     | Keyboard | LEFT            |
| L-Joystick Right    | Keyboard | RIGHT           |
| L-Joystick Press    | Keyboard | ESC             |
| A (Nintendo Layout) | Keyboard | Z               |
| B (Nintendo Layout) | Keyboard | X               |
| X (Nintendo Layout) | Keyboard | Z               |
| Y (Nintendo Layout) | Keyboard | X               |
| A (Xbox Layout)     | Keyboard | X               |
| B (Xbox Layout)     | Keyboard | Z               |
| X (Xbox Layout)     | Keyboard | X               |
| Y (Xbox Layout)     | Keyboard | Z               |
| Circle (PS Layout)  | Keyboard | Z               |
| Cross (PS Layout)   | Keyboard | X               |
| Triangle (PS Layout) | Keyboard | Z               |
| Square (PS Layout) | Keyboard | X               |
| SELECT / - (Nintendo Layout) | Keyboard | SPACE           |
| START / + (Nintendo Layout)   | Keyboard | ENTER           |
| BACK (Xbox Layout) | Keyboard | SPACE           |
| MENU (Xbox Layout)   | Keyboard | ENTER           |
| SHARE (PS Layout) | Keyboard | SPACE           |
| OPTIONS (PS Layout)   | Keyboard | ENTER           |
| L1 / LB / SL        | Keyboard | A               |
| R1 / RB / SR        | Keyboard | S               |
| L2 / LT             | Keyboard | A               |
| R2 / RT             | Keyboard | S               |

When you have it properly configured, head to Shortcuts from left hamburger menu, tap the 3 dots under Trill icon, choose "Settings", swipe to "ADVANCED", and change the Profile to what you just configured. And finally, tap OK below. 

### Some suggestions
You may change your on screen keyboard to float mode, so the matchmaking code text box will not be covered by keyboard. 

Unfortunately, you can't copy and paste matchmaking code, so you'll have to input manually. We recommend you use as easy as possible matchmaking code.

You can easily Exit Trill from Settings menu.

Now you're ready for Netbattle on the go. To run Trill next time, simply open Winlator, and open Trill from Shortcuts.

