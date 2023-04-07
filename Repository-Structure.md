# Windows

GnollHack is compiled on Windows using Visual Studio. The Visual Studio solution is used to compile the following versions of GnollHack:

- Windows/ASCII
- Windows/GUI *(ComCtl32)*
- Android *(Xamarin.Forms)*
- iOS *(Xamarin.Forms)*

## Solution File

The Visual Studio 2022 solution `GnollHack.sln` is found under `win\win32\vs2017`.

## Projects

The solution contains the following projects:

### dgncomp
- Dungeon compiler for Windows

### dgncompdroid
- Dungeon compiler for Android and iOS

### dlb
- GnollHack data librarian
- Dlb is a file archiving tool in the spirit of tar for GnollHack. It is used to maintain the archive files from which GnollHack reads  special level files and other read-only information.  Note that like tar the command and option specifiers are specified as a continuous string and are followed by any arguments required in the same order as the option specifiers.
- This facility is optional and may be excluded during GnollHack configuration.
- For Windows

### dlbdroid
- dlb for Android and iOS

### GnollHack
- ASCII version of GnollHack on Windows
- Win32 console application

### GnollHackClient
- Xamarin.Forms common project (for Android and iOS)

### GnollHackClient.Android
- Xamarin.Forms / Xamarin.Android project (main project for Android)

### GnollHackClient.Android.Bindings
- Xamarin.Forms / Xamarin.Android Bindings project (for FMOD on Android)

### GnollHackClient.iOS
- Xamarin.Forms / Xamarin.iOS project (main project for iOS)

### GnollHackClient.UWP
- Xamarin.Forms / Xamarin.UWP project (main project for Universal Windows Platform)
- Not implemented

### GnollHackCommon
- Shared code between GnollHack Xamarin projects

### gnollhackdroid
- GnollHack C library for Android
- Compiles into a .so file

### gnollhackios
- GnollHack C library for iOS
- Compiles into a .a file

### gnollhacklib
- GnollHack C library for Windows
- Compiles into a .dll file

### GnollHackServer
- Unused project for running GnollHack on a Windows server
- ASP.NET Core 3.1 project

### GnollHackW
- Graphical version of GnollHack on Windows
- Win32 project using ComCtl32 controls (see https://learn.microsoft.com/en-us/windows/win32/controls/window-controls)

### levcomp
- Special level compiler for Windows versions of GnollHack

### levcompdroid
- Special level compiler for Android and iOS versions of GnollHack

### makedefs
- GnollHack miscellaneous build-time functions
- For Windows

### makedefsdroid
- GnollHack miscellaneous build-time functions
- For Android and iOS

### nh340key
- Keyboard input handler

### nhdefkey
- Keyboard input handler

### nhraykey
- Keyboard input handler

### PDCurses
- PDCurses is a public domain curses library for DOS, OS/2, Windows console, X11, and SDL, implementing most of the functions available in X/Open and System V R4 curses.
- See https://pdcurses.org/

### recover
- Crash recovery utility

### SourceFileTimeStamper
- Unused C# project for time stamping source files
- C# console application

### tile2bmp
- Unused C project that creates individual BMP tiles based on text files
- Instead GnollHack's tile set is in [its own repository](https://github.com/hyvanmielenpelit/GnollHackTileSet). All tiles are PNG files.

### tilemap
- Unused C project that compiles individual BMP files into a tile map
- Instead GnollHack's tile set is created using [TileSetCompiler](https://github.com/hyvanmielenpelit/TileSetCompiler) and [individual PNG files](https://github.com/hyvanmielenpelit/GnollHackTileSet).

### uudecode
- Unused C project