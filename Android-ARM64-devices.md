This section introduces how to run Trill on Android devices with Winlator.

We're looking for experienced developers for porting this app to native APK. For now, you'll have to utilize Winlator.

## Prerequisites
Your Android device needs to have ARM64 support and as powerful enough as possible, otherwise Trill will not run. As of writing, it's tested on following devices:
- Motorola edge 60 pro (Android 16, with MediaTek Dimensity 8350 Extreme)
- Redmi K20 Pro / Xiaomi 9T Pro (Android 15, with Qualcomm Snapdragon 855)
- Nokia X100 (Android 11, with Qualcomm Snapdragon 480)
- Lenovo Tab M10 Plus (TB125FU, Android 13, with MediaTek Helio G80)

## Get Started
You can download latest Winlator from here: https://github.com/brunodev85/winlator/releases

When creating Container, you can adjust the screen resolution according to the spec of your device. Ideally the height should be divisible by 160, such as 854x480, 1920x1080, 2560x1440. If you're not confident, choose 854x480.

However, you'll need to change Graphics Driver according to your device's processor. Sometimes the default Vortek (Universal) doesn't work, and in this case you'll have to change the Graphics Driver. If your device has Qualcomm processor, choose "Turnip (Adreno)". Otherwise, choose "VirGL (Universal)", but it may not work reliably.