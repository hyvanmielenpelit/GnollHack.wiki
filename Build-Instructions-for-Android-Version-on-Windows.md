*This page is still incomplete.*

## Preparation

1. Install Visual Studio — [[Visual Studio Installation for Mobile Version Development]]
2. Clone Repository — [[Clone Repository in Visual Studio]]
3. Install WSL and Required Programs — [[Install Windows Subsystem for Linux]]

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
5. If you want to use Xamarin Debugger, enable **Fast Deployment** in the project options.
6. C++ debugger works with and without **Fast Deployment**.
7. Select ARM64 as your solution platform in the menu bar.
8. Select debug as your solution configuration in the menu bar.
9. Hit the green Start button to debug.