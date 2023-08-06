# Android & iOS

## Problems

### Problem 1

Game Crashes

#### Reason 1: GPU acceleration on some devices causes crashes.

- **Solution:** Disable GPU Acceleration in the settings.

#### Reason 2: Your device does not have enough RAM (less than 3 GB).

- **Info:** You can first check [[supported iPhones and iPads]] out. Unsupported Android devices are already filtered out by Google Play Store.
- **Solution:** Restart the device and disable Load Sound Banks in GnollHack's settings (you will hear no audio, then, though).​

### Problem 2

Game starts with a dark gray GnollHack logo but then the main screen does not appear (except maybe for the background)

#### Reason: You have disabled animations.​

- **Fix 1:** *(Samsung Galaxy phones and tablets)* Go to Android's **Settings → Accessibility → Visibility Enhancements** and disable **Remove Animations**.
- **Fix 2:** Go to **Android's Settings → (System) → Developer options** and set:​
    - Window animation scale to 1x
    - Transition animation scale to 1x
    - Animator duration scale to 1x

    If you do not have **Developer options** enabled, you can follow [these instructions](https://developer.android.com/studio/debug/dev-options#enable) to get them enabled, even though in that case it is unlikely that these settings are not at their default values. Note that the location of Developer Options varies by phone, so that it sometimes is in the root level of the settings and sometimes under **Settings → System**.​



## Tools

### Activate *Send Diagnostic Data* in Settings

This enables the mobile client to send diagnostic data to a private channel on the GnollHack Discord server.

# Windows