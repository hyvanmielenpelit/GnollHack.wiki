## Overview

GnollHack supports the following downloads:
- **Android**
    - Google Play Store
- **iOS**
    - Apple App Store
- **macOS** — Apple Silicon Macs with an M1 or later processor
    - Mac App Store — Uses iOS Version
- **Windows – Modern Version**
    - Steam
    - GitHub – msix file
- **Windows – Legacy Version**
    - GitHub – zip file

## Android

<a href="https://play.google.com/store/apps/details?id=com.soundmindentertainment.gnollhack"><img alt="Get it on Google Play" src="https://images.gnollhack.com/android/google-play-badge-nospacing.png" height="80" /></a>

Google Play and the Google Play logo are trademarks of Google LLC.

**Please [[disable auto-update|Disable Auto-Update on Android]] for GnollHack in Google Play Store.**

### Additional Information

- View [[Supported Android Devices]].
- [[Game performance in CPU rendering on Android devices]] — Discover how fast GnollHack renders on CPU.

## iOS
<a href="https://apps.apple.com/app/gnollhack/id1626979951" style="height:80px;"><img alt="Download on the App Store" src="https://user-images.githubusercontent.com/16661034/226737460-9a57591a-9ca6-4a01-ae4e-14ed454c3d02.jpg" height="80" /></a>

**Please [[disable auto-update|Disable App Updates on iOS]] in the iOS Phone Settings.**

### Additional Information

- Requires 3 GB RAM but may work with 2 GB RAM. View [[supported iPhones and iPads]].
- Please [[enable Share iPhone/iPad Analytics with App Developers]] to share crash logs with us.
- [[Game performance in CPU rendering on iPhones and iPads]] — Discover how fast GnollHack renders on CPU.

## Modern Windows

### Steam

<p><a href="https://store.steampowered.com/app/3558190/GnollHack/?utm_source=wiki"><img src="https://github.com/user-attachments/assets/43b417d6-b2aa-42f4-87d1-be223924c51e" height="80" /></a></p>

#### Auto-Update Can't Be Disabled

You can't disable auto-update in Steam, but if your saved games become invalid, you can revert back to a compatible version of GnollHack as follows:
1. Go to GnollHack Properties in Steam.
2. Go to the Betas tab.
3. Select a compatible version of GnollHack there.

#### Steam Platform Features

- **Save File Synchronization** — Sync your saved games across multiple PCs.
- **Revert to Old Version** — You can revert to an old version using the Betas tab in the GnollHack properties in Steam *(see above)*.

#### Troubleshooting the Steam Version

##### Loading Doesn't Finish

For some people, the loading doesn't finish after they click the Play Game button. If you encounter this problem, you need to install the game using an MSIX package (see below). For some reason, your system is incompatible with the _unpackaged_ Steam version.

### MSIX Package in GitHub Releases

If the Steam version doesn't work for you, you can install an MSIX packaged version from GitHub Releases.

#### 1. Download the Game as MSIX Package from GitHub Releases

<p><a href="https://github.com/hyvanmielenpelit/GnollHack/releases"><img src="https://github.com/user-attachments/assets/ca2218dd-3c82-41f1-907a-4d2006a46b00" height="80" /></a></p>

- Please note that the MSIX package has a **.msix extension** so that you download the right file.
- The icon of GnollHack installed using the MSIX package will have a blue background.

#### 2. Install the Game

Install the game using these instructions: [[Installing MSIX Packages on Windows 10 and 11]]
- You need admin rights to do so.

### Additional Information

- [[System Requirements for Modern Windows Port|System Requirements for Modern Windows Port (.NET MAUI/WinUI 3)]]
- [[Troubleshooting Gameplay Problems of Modern Windows Port|Troubleshooting Gameplay Problems of Modern Windows Port (.NET MAUI/WinUI 3)]]
- [[CPU and GPU Usage Modes in Modern Windows Port|CPU and GPU Usage Modes in Modern Windows Port (.NET MAUI/WinUI 3)]]
- [[Known Issues in Modern Windows Port|Known Issues in Modern Windows Port (.NET MAUI/WinUI 3)]]
- [[How Modern Windows Version Differs from Legacy Windows Version]]

## Modern macOS

### Play iOS Version Using macOS Native Support for iOS Apps

You can run the iOS version of GnollHack on Apple Silicon Macs with an M1 or later processor.

<p><a href="https://apps.apple.com/app/gnollhack/id1626979951"><img src="https://github.com/hyvanmielenpelit/GnollHack/assets/16661034/4e7413e5-da90-4234-a4fc-bf8378f55664" height="80"></a></p>

#### Notes

- Keyboard shortcuts do not work.

### Full macOS Version using Mac Catalyst

***Not yet released — Coming somewhere between 2025 and 2027!***

## Legacy Windows

The legacy Windows version of GnollHack is available on the GitHub releases page. 

<p><a href="https://github.com/hyvanmielenpelit/GnollHack/releases"><img src="https://github.com/user-attachments/assets/ca2218dd-3c82-41f1-907a-4d2006a46b00" height="80" /></a></p>

- You need to download **the ZIP file** and extract it.
- **GnollHack.exe** is the ASCII version of the game. It has no sounds.
- **GnollHackW.exe** is the graphical version of the game. It also has sounds.

### Installation Instructions

1. Unzip the ZIP file to a folder on your computer.
2. Click **GnollHack.exe** or **GnollHackW.exe** to play.

## Legacy macOS and Linux

There are no graphical legacy macOS and Linux versions of GnollHack. Therefore, you need to do the following:

1. Download the <a href="#legacy-windows">legacy Windows app</a>.
2. Run it with [Wine](https://www.winehq.org/) or [PlayOnMac](https://www.playonmac.com/en/).
