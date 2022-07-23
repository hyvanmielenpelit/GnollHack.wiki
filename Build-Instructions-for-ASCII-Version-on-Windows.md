## Preparation

1. Install Visual Studio — [[Visual Studio Installation for ASCII and Windows GUI Version Development]].
2. Clone Repository — [[Clone Repository in Visual Studio]].
3. Open **GnollHack.sln** in `C:\Repositories\hyvanmielenpelit\GnollHack\win\win32\vs2017` in Visual Studio.

## Build

1. In Solution Explorer, right-click on GnollHack solution and select Properties at the end of the pop-up menu. This opens a window entitled "Solution 'GnollHack' Property Pages". In the list box on the left, select Configuration Properties/Configuration. A table of projects in the solution should appear. In Build column, untick **GnollHackW** and **GnollHackXW** from being built, unless you have the requisite tilemap and FMOD sound banks.
2. Build GnollHack using **Build->Run Code Analysis on Solution**.
3. You should now be able to find GnollHack.exe at `C:\Repositories\hyvanmielenpelit\GnollHack\bin\Debug\x64`. Double-click on it to play.
