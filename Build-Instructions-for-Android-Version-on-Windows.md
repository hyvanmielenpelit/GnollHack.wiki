## Preparations

### Devices

You need the following devices to follow these instructions:
1. **Windows computer** — Windows 10 or later, 16 GB or 32 GB RAM, 512 GB or 1 TB SSD space.
2. **Android device** — Android 5.0 or later but preferably Android 12 or later, 3 GB or more RAM, 4 GB or more free storage space.

### Software Installation

On the windows computer, do the following:

1. Install Visual Studio — [[Visual Studio Installation for Mobile Version Development]]
2. Clone Repository — [[Clone Repository in Visual Studio]]
3. Install WSL and Required Programs — [[Install Windows Subsystem for Linux]]
4. Create `C:\Xamarin\Archives` in File Explorer and set **Archives Location** to it in **Visual Studio → Tools → Options → Xamarin**.

### Android Device Preparation

1. Enable **Developer Mode** and **USB Debugging** — [Configure on-device developer options in Android](https://developer.android.com/studio/debug/dev-options)

## Startting Debugging or Creating Archive

1. [[Open GnollHack Solution in Visual Studio]].
2. [[Install Tile Maps and FMOD Sound Banks]].
3. [[Install Main Menu Background Videos]].
4. Set **GnollHackClient.Android** as a startup project.
5. If you don't want to build the **GnollHackClient.iOS** project, you need to go to the **Configuration Manager** (e.g. Build → Configuration Manager) and **uncheck GnollHackClient.iOS** and **gnollhackios** projects from the projects to be built.
6. Start Windows Subsystem for Linux (WSL) from the start menu.
7. In WSL, start SSH by typing `sudo service start ssh`.

## Debugging

1. Attach your Android device to your computer using a USB cable.
2. Allow **USB debugging** on the device if asked.
1. Select your **Android device** in the menu bar.
2. If you want to use Xamarin Debugger, enable **Fast Deployment** in the Android options.
3. C++ debugger works with and without **Fast Deployment**.
4. Select **Any CPU** as your solution platform in the menu bar. _(**ARM64** might work, too.)_
5. Select **Debug** as your solution configuration in the menu bar.
6. Select **APK** as the package format in the Android options (it's faster).
7. **Rebuild solution**.
8. Hit the green **Start button** to start debugging.

If the C++ debugger crashes with `SIGPWR`, you need to stop the debugging process in an early breakpoint and write the following in the **Command Window**:

```
Debug.MIExec handle SIGPWR nostop noprint
Debug.MIExec handle SIGXCPU nostop noprint
```

## Sound Bank Verification

GnollHack verifies the sound banks on start up. If you get error popups on start up and sounds don't play, you have a mismatch between installed sound banks and the verification info in **[ghsettings.json](https://github.com/hyvanmielenpelit/GnollHack/blob/master/win/win32/winclisrv/GnollHackClient/GnollHackClient/Assets/ghsettings.json)** file under the **Assets** directory in the **GnollHackClient** project. The sound banks can be older or newer than what is listed in the repository. In any case, you need to get new sound bank files or update the right information to the **ghsettings.json** file. See [tasks to do before building](#tasks-to-do-before-building) for more info.

## Creating APK/AAB Archive Package

1. Select the desired package format (APK or "bundle" for AAB) in the Android options.
2. Select **Any CPU** as your solution platform in the menu bar. _(**ARM64** might work, too.)_
3. Select **Release** as your solution configuration in the menu bar.
4. Disable **Fast deployment** in the Android options.
5. Select **Build → Archive** or right-click on the project and select **Archive**.

This will create an unsigned APK/AAB package.


## Preparations for Signing APK/AAB

### 1. Creating the Keystore File

1. In the Archive Manager, find the created archive and select **Distribute**.
2. Select **Ad Hoc**.
3. Click the green plus sign to add a new **signing identity**.
4. Fill all the fields and hit Create.
5. Write down the **password** used to create the signing identity.
6. Double-click the created identity in the identity list.
7. Select **View in Explorer**.
8. Write down the full path to the keystore file. You will need it later, when you sign archives with **jarsigner**.

### 2. Download Java Development Kit for Windows

- [Download JDK for Windows](https://www.oracle.com/java/technologies/javase-downloads.html)


## Signing APK/AAB

Once the APK/AAB package has been created, you need to sign it with **jarsigner**.

1. In the Archive Manager, find the created archive and select **Open Folder**.
2. Open **Windows Powershell** (Windows 10) or **Terminal** (Windows 11)
    - **Windows 10:** In the File Explorer menu, click **File → Open in Windows Powershell**.
    - **Windows 11:** You can right-click on free space in the File Explorer window and select **Open in Terminal**.

Then write:

`&"C:\Program Files\Java\jdk-[jdk-version]\bin\jarsigner" -verbose -sigalg SHA256withRSA -digestalg SHA-256 -keystore "[created-key-store-location]" ./com.soundmindentertainment.gnollhack.aab [your-keystore-identity]`

where:
- [jdk-version] is the version of JDK installed, for example, `16.0.2`.
- [created-key-store-location] is the location of the keystore created above, for example, `C:\Users\tommi\AppData\Local\Xamarin\Mono for Android\Keystore\tommi-hmp\tommi-hmp.keystore`
- [your-keystore-identity] is the name of the identity for which the keystore file was created, for example, `tommi-hmp`.

For example, our command is:

`&"C:\Program Files\Java\jdk-16.0.2\bin\jarsigner" -verbose -sigalg SHA256withRSA -digestalg SHA-256 -keystore "C:\Users\tommi\AppData\Local\Xamarin\Mono for Android\Keystore\tommi-hmp\tommi-hmp.keystore" ./com.soundmindentertainment.gnollhack.aab tommi-hmp`

When asked, please provide the password used to create the signing identity.

The package is now signed and ready to be uploaded to Google Play Store.


## Notes
### Tasks to Do Before Building
1. If you have *updated mobile sound banks*, you need to get their **SHA256 fingerprints** (using [7-zip](https://www.7-zip.org/), for example) and put them into **[ghsettings.json](https://github.com/hyvanmielenpelit/GnollHack/blob/master/win/win32/winclisrv/GnollHackClient/GnollHackClient/Assets/ghsettings.json)** file under the **Assets** directory in the **GnollHackClient** project. This you must do before debugging or creating an archive package.
2. When you publish a new version of the game to Google Play Store, you need to increase **android:versionCode** in the **[Android manifest](https://github.com/hyvanmielenpelit/GnollHack/blob/master/win/win32/winclisrv/GnollHackClient/GnollHackClient.Android/Properties/AndroidManifest.xml)** by 1.