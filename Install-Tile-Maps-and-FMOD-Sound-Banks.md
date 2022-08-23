We cannot include **tile maps** and **FMOD sound banks** in the repository, because they are simply too big. You can download them from the links below.

## Tile Maps

Tile maps are two large PNG files:
- gnollhack_64x96_transparent_32bits.png
- gnollhack_64x96_transparent_32bits-2.png

You can build them using [TileSetCompiler](https://github.com/hyvanmielenpelit/TileSetCompiler) and [GnollHackTileMap](https://github.com/hyvanmielenpelit/GnollHackTileSet) repositories. The [README.md](https://github.com/hyvanmielenpelit/GnollHackTileSet#readme) file of the GnollHackTileSet repository has instructions how to do it.

## FMOD Sound Banks
There are 8 FMOD sound banks files. They come in two flavors: Desktop and Mobile.

- There are 4 desktop sound banks, which are used for the Windows GUI version.
- There are 4 mobile sound banks, which are used for the Android and iOS versions.

They are in respective subdirectories: Desktop and Mobile. The sound banks are:

- **Auxiliary.bank** — Contains most voice overs.
- **Intro.bank** — Contains voice overs for the intro.
- **Master.bank** — Contains background music and sound effects.
- **Master.strings.bank** — A special bank which contains the string lookup of event path to GUID.

Both desktop and mobile sound banks have the same names.

You can download the sound banks from [this link](https://drive.google.com/drive/folders/1LQ5G7cSWiv712M73-6e2TvzJqpk4EEqi?usp=sharing).

## Installing the Files

1. Copy the tile map files to the `win\win32` directory.
2. Copy the sound banks to the `win\win32\bank` directory so that on the first level are `Desktop` and `Mobile` subdirectories.

### Additional Step for Android and iOS

If you are building GnollHack for Android or iOS, you might need to do a third step:

3. If you have banks, the information of which is not updated to the GitHub repository, you need to put their **SHA256 fingerprints and other info** to the [ghsettings.json](https://github.com/hyvanmielenpelit/GnollHack/blob/master/win/win32/winclisrv/GnollHackClient/GnollHackClient/Assets/ghsettings.json) file in the GnollHackClient project (it is in the Assets directory).

If you do not, the banks are discarded in the app start up, because the mobile apps verify that the banks are indeed correct.

You can use [7-zip](https://www.7-zip.org/) to get the SHA256 fingerprints.

## Important Notice

Note that the tile maps and sound banks must be aligned with the code. The links above are to the **most recent** tile maps and sound banks that we have built. We do not guarantee that they are aligned with the most recent commit in the repository.