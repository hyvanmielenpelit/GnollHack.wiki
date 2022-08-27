## Tile Maps

### Overview

Tile maps are two large PNG files:
- gnollhack_64x96_transparent_32bits.png
- gnollhack_64x96_transparent_32bits-2.png

### Building

You can build them using [TileSetCompiler](https://github.com/hyvanmielenpelit/TileSetCompiler) and [GnollHackTileMap](https://github.com/hyvanmielenpelit/GnollHackTileSet) repositories. The [README.md](https://github.com/hyvanmielenpelit/GnollHackTileSet#readme) file of the GnollHackTileSet repository has instructions how to do it.

### Prebuilt Tile Maps

You can find prebuilt tile maps in the [Releases](https://github.com/hyvanmielenpelit/GnollHackTileSet/releases) section of the GnollHackTileSet repository.

## FMOD Sound Banks

### Overview 

There are 8 FMOD sound banks files. They come in two flavors: Desktop and Mobile.

- There are 4 desktop sound banks, which are used for the Windows GUI version.
- There are 4 mobile sound banks, which are used for the Android and iOS versions.

They are in respective subdirectories: Desktop and Mobile. The sound banks are:

- **Auxiliary.bank** — Contains most voice overs.
- **Intro.bank** — Contains voice overs for the intro.
- **Master.bank** — Contains background music and sound effects.
- **Master.strings.bank** — A special bank which contains the string lookup of event path to GUID.

Both desktop and mobile sound banks have the same names.

### Building

You can **build the sound banks** using [FMOD Studio](https://www.fmod.com/) 2.00.09 and the files in the [GnollHackSoundSet](https://github.com/hyvanmielenpelit/GnollHackSoundSet) repository. The GnollHackSoundSet repository contains also [build instructions](https://github.com/hyvanmielenpelit/GnollHackSoundSet#readme).

##¤ Prebuilt Sound Banks

You can find prebuilt sound banks in the [Releases](https://github.com/hyvanmielenpelit/GnollHackSoundSet/releases) section of the GnollHackSoundSet repository.

## Installing the Files

1. Copy the tile map files to the `win\win32` directory.
2. Copy the sound banks to the `win\win32\bank` directory so that on the first level are `Desktop` and `Mobile` subdirectories.

## Verifying Mobile Sound Banks

- *Main article: [[Verify Mobile Sound Banks]]*

If you are building GnollHack for Android or iOS, you need to verify the mobile sound banks. If you have banks, the information of which is not updated to the GitHub repository, you need to put their **SHA256 fingerprints and other info** to the [ghsettings.json](https://github.com/hyvanmielenpelit/GnollHack/blob/master/win/win32/winclisrv/GnollHackClient/GnollHackClient/Assets/ghsettings.json) file in the GnollHackClient project (it is in the Assets directory).

If you do not, the banks are discarded in the app start up, because the mobile apps verify that the banks are indeed correct.

You can use [7-zip](https://www.7-zip.org/) to get the SHA256 fingerprints.