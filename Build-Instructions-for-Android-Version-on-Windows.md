*This page is still incomplete.*

## Preparation

1. Install Visual Studio — [[Visual Studio Installation for Mobile Version Development]]
2. Clone Repository — [[Clone Repository in Visual Studio]]
3. Install WSL and Required Programs — [[Install Windows Subsystem for Linux]]
4. Create `C:\Xamarin\Archives` in File Explorer and set **Archives Location** to it in **Visual Studio → Tools → Options → Xamarin**.

## Attaching Android Device

1. Enable Developer Mode on your Android device.
2. Enable USB Debugging in Developer Settings.
3. Attach your Android device to our computer using a USB cable.
4. Allow USB debugging when asked.

## Starting Windows Subsystem for Linux

Each time you start development in Visual Studio, you must also do:

1. Start WSL from the start menu.
2. In WSL, start SSH by typing `sudo service start ssh`.

## Debug

1. Open **GnollHack.sln** in `C:\Repositories\hyvanmielenpelit\GnollHack\win\win32\vs2017` in Visual Studio.
2. [[Install Tile Maps and FMOD Sound Banks]]
3. Set **GnollHackClient.Android** as a startup project.
4. Select your **Android device** in the menu bar.
5. If you want to use Xamarin Debugger, enable **Fast Deployment** in the Android options.
6. C++ debugger works with and without **Fast Deployment**.
7. Select **ARM64** as your solution platform in the menu bar.
8. Select **Debug** as your solution configuration in the menu bar.
9. Hit the green Start button to debug.

## Creating APK/ABB Package

1. Select the desired package format in the project options.
2. Select **ARM64** as your solution platform in the menu bar.
3. Select **Release** as your solution configuration in the menu bar.
4. Disable **Fast deployment** in the Android options.
5. Select **Build → Archive** or right-click on the project and select **Archive**.

This will create an unsigned APK/ABB package.

## Signing APK/ABB

