## 1. Install Visual Studio 2022 Community
Make sure Visual Studio 2022 is installed and up to date. You need the following workloads and individual components:

### Workloads
#### All Versions of Game

1. Desktop development with C++

#### Additional Workloads for Android and iOS Versions of Game

2. ASP.NET and web development
3. Mobile development with .NET
4. .NET desktop development
5. Universal Windows Platform development
6. Mobile development with C++
7. Linux and embedded development with C++

### Individual components

#### All Versions of Game

1. MSVC v141 - VS 2017 C++ x64/x86 build tools (v14.16)
2. MSVC v142 - VS 2017 C++ x64/x86 build tools (v14.129-16.11)

#### Additional Individual Components for Android and iOS Versions of Game

3. Windows 10 SDK (10.0.18362.0)
4. .NET Core 3.1 Runtime (LTS)

## 2. Clone the Repository

1. Start Visual Studio and go to File->Clone Repository... In "Repository location" text box, write `git clone https://github.com/hyvanmielenpelit/GnollHack.git` and in "Path" text box, write the the directory of your GnollHack repository. (If it is several levels beneath an existing directory, you may want to create this directory in advance.)
2. Click "Clone" to download the sources from GitHub.
3. Open GnollHack.sln from [directory path of your GnollHack repository]/win/win32/vs2017 in Visual Studio.

## 3a. Build Instructions for Windows ASCII Version (GnollHack)
1. In Solution Explorer, right-click on GnollHack solution and select Properties at the end of the pop-up menu. This opens a window entitled "Solution 'GnollHack' Property Pages". In the list box on the left, select Configuration Properties/Configuration. A table of projects in the solution should appear. In Build column, untick GnollHackW and GnollHackXW from being built, unless you have the requisite tilemap and FMOD sound banks.
2. Build GnollHack using Build->Run Code Analysis on Solution.
3. You should now be able to find GnollHack.exe at [directory path of your GnollHack repository]\bin\Debug\x64. Double-click on it to play.

## 3b. Build Instructions for Windows GUI Version (GnollHackW)
1. Copy the latest tile maps *(not included in the repository)* to the `win\win32` directory.
2. Copy the latest sound banks *(not included in the repository)* to the `win\win32\banks` directory so that on the first level are `Desktop` and `Mobile` directories.
3. Choose the **x64** solution platform in the menu bar.
4. Right click on the GnollHackW project and choose **Analysis and Code Cleanup → Run Code Analysis on GnollHackW**.
5. You should now be able to find GnollHackW.exe at [directory path of your GnollHack repository]\bin\Debug\x64. Double-click on it to play.

## 3c. Build Instructions for Android (GnollHackClient.Android)

## 3d. Build Instructions for iOS (GnollHackClient.iOS)