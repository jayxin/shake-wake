# ShakeWake

An Android app that **wakes up your phone screen by shaking the phone** — a solution for phones with a broken Power button.

## Features
- Shake detection via Accelerometer (ported from android-shake-detector-1.4)
- Runs in the background as a Foreground Service
- Auto-start after phone reboot
- Sensitivity slider (1.0 – 3.0 G-force)
- Shake count slider (1–5×)
- Premium dark UI
- Supports **Android 7 – 14** (minSdk 24)

## How to Use
1. Install the APK
2. Open the app → turn on the toggle
3. Turn off the phone screen another way (double-tap the lock screen if available, or let it sleep automatically)
4. Shake the phone → the screen wakes up

## Important Notes per Brand

| Brand | Extra Steps |
|-------|-------------|
| Xiaomi MIUI/HyperOS | Settings → Apps → ShakeWake → Autostart → Enable |
| Samsung One UI | Settings → Battery → Background usage limits → Allow |
| OPPO ColorOS | Settings → App Management → ShakeWake → Allow Autostart |
| Infinix XOS | Settings → App → ShakeWake → Background Running → Allow |
| Vivo FuntouchOS | iManager → App Permissions → Autostart |

## Build
```bash
./gradlew assembleDebug
```
The APK is available at `app/build/outputs/apk/debug/app-debug.apk`

## Source
The shake detection logic is ported from [android-shake-detector v1.4](https://github.com/netodevel/android-shake-detector) by @netodevel.
