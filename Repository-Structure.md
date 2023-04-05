# Windows

GnollHack is compiled on Windows using Visual Studio.

## Visual Studio Solution Structure

This is overview of the Visual Studio solution on Windows. The solution is used to compile the following versions of GnollHack:

- Windows/ASCII
- Windows/GUI
- Android
- iOS

### Solution File

The Visual Studio 2022 solution `GnollHack.sln` is found under `win\win32\vs2017`.

### Projects

The solution contains the following projects:

#### dgncomp
- Dungeon compiler for Windows and Linux

#### dgncompdroid
- Dungeon compiler for Android and iOS

#### dlb

#### dlbdroid

#### GnollHack
- ASCII version of GnollHack on Window

#### GnollHackClient
- Xamarin.Forms common project (for Android and iOS)

#### GnollHackClient.Android
- Xamarin.Android project (main project for Android)

#### GnollHackClient.Android.Bindings
- Xamarin.Android Bindings project (for FMOD on Android)

#### GnollHackClient.iOS
- Xamarin.iOS project (main project for iOS)

¤¤¤¤ GnollHackClient.UWP
- Xamarin.UWP project (main project for Universal Windows Platform)

#### GnollHackCommon
- Shared code between GnollHack Xamarin projects

#### gnollhackdroid
- GnollHack C library for Android
- Compiles into a .so file

#### gnollhackios
- GnollHack C library for iOS
- Compiles into a .a file

#### gnollhacklib

#### GnollHackServer
- Unused project for running GnollHack on a Windows server
- ASP.NET Core 3.1 project

#### GnollHackW
- Graphical version of GnollHack on Windows
- Win32 project

#### levcomp
- Level compiler for Windows versions of GnollHack

#### levcompdroid
- Level compiler for Android and iOS versions of GnollHack

#### makedefs
- Definition compiler for Windows

#### makedefsdroid
- Definition compiler for Android and iOS

#### nh340key
- Keyboard input handler

#### nhdefkey
- Keyboard input handler

#### nhraykey
- Keyboard input handler

#### PDCurses

#### recover
- Crash recovery utility

#### SourceFileTimeStamper
- Unused C# project for time stamping source files

#### tile2bmp

#### tilemap

#### uudecode
