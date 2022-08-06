*This page is incomplete.*

## 1. Preparations

### 1.1. Devices

You need the following devices to follow these instructions:
1. **Windows computer** — Windows 10 or later, 16 GB or 32 GB RAM, 512 GB or 1 TB SSD space.
2. **Mac computer** — macOS 12 (Monterey) or later, M1 processor or better, 512 GB or more SSD space.
3. **iPhone or iPad** — iOS 13 or later, 3 GB or more RAM, 4 GB or more free storage space.

### 1.2. Software Installation on Windows computer

On the windows computer, do the following:

1. Install Visual Studio — [[Visual Studio Installation for Mobile Version Development]]
2. Clone Repository — [[Clone Repository in Visual Studio]]
3. Install WSL and Required Programs — [[Install Windows Subsystem for Linux]]
4. Create `C:\Xamarin\Archives` in File Explorer and set **Archives Location** to it in **Visual Studio → Tools → Options → Xamarin**.
5. Create `C:\Xamarin\iOSArchive` in File Explorer and set **Archives Location** to it in **Visual Studio → Tools → Options → Xamarin → iOS Settings**.
6. In Windows, browse for environmental variables. Change both `TEMP` to `C:\Temp` and `TMP` to `C:\Temp`. Create the `C:\Temp` directory.
7. [[Install PuTTY and PSCP and Create Download Scripts for Static iOS Library Project]].
8. Restart Visual Studio 2022 and the computer.

### 1.3. Software Installation and Configuration on Mac computer

1. Install [Xcode](https://apps.apple.com/us/app/xcode/id497799835) from App Store.
2. Install [Visual Studio for Mac 2022](https://visualstudio.microsoft.com/vs/mac/).
3. [[Enable Xamarin.iOS Connections]].
4. [[Install vcremote for Static iOS Library Project]].
5. [[Enroll for Apple Development Program (Mac)]].
6. [[Create Development Certificate and Profile]].

### 1.4. iOS Device Preparation

