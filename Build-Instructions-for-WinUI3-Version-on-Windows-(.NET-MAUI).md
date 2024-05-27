## Preparations

### Devices

You need the following devices to follow these instructions:
1. **Windows computer** — Windows 10 or later, 16 GB or 32 GB RAM, 512 GB or 1 TB SSD space.

### Software Installation

1. Install the latest Visual Studio version with up-to-date support for .NET MAUI 9.0 Preview 4.
2. Clone this [GnollHack repository](https://github.com/hyvanmielenpelit/GnollHack)
3. [[Install Tile Sets and FMOD Sound Banks]].
4. [[Install Secrets File]].
5. (You probably do not need to build Android or iOS Xamarin.Forms apps. They will create various files for the .NET MAUI app based on Xamarin.Forms files, but most likely you won't need these files for .NET MAUI Windows version.)
6. Locate `GnollHack.sln` in `win\win32\vs` directory and follow the instructions to build Windows version of the game using [[Build Instructions for Windows GUI Version on Windows]]. This will create NetHack game data file called `nhdat` in Windows format and copy it together with `credit`, `defaults.gnh`, `license`, `symbols`, `sysconf`,  and `xcredits `to `win\win32\xpl\GnollHackM\Platforms\Windows\gnh`.
7. Locate `GnollHackM.sln` in `win\win32\xpl\GnollHackM` directory and open it in Visual Studio.
8. Rebuild the GnollHackM solution.

## Starting Debugging or Creating Archive

1. [[Open GnollHackM Solution in Visual Studio]]. This is different from the normal GnollHack solution.
2. Select the right solution configuration in the menu bar:
    - **Debugging** — Select **Debug**.
    - **Archiving** — Select **Release**.

## Debugging

1. [[Rebuild Solution]].
2. Hit the green **Start button** to start debugging.