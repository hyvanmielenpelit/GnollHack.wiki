We cannot include **tile maps** and **FMOD sound banks** in the repository, because they are simply too big. You need to get the files [[from us|Contact Information]].

## Tile Maps

Tile maps are two large PNG files:
- gnollhack_64x96_transparent_32bits.png
- gnollhack_64x96_transparent_32bits-2.png

## FMOD Sound Banks
There are 6 FMOD sound banks files. They come in two flavors: Desktop and Mobile.

- There are 3 desktop sound banks, which are used for the Windows GUI version.
- There are 3 mobile sound banks, which are used for the Android and iOS versions.

They are in respective subdirectories: Desktop and Mobile. The sound banks are:

- Auxiliary.bank
- Master.bank
- Master.strings.bank

Both desktop and mobile sound banks have the same names.

## Installing the Files

1. Copy the tile map files to the `win\win32` directory.
2. Copy the sound banks to the `win\win32\bank` directory so that on the first level are `Desktop` and `Mobile` subdirectories.
