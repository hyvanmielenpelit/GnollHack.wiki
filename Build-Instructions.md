## Linux (ASCII)
1. Make sure gcc, bison, flex, and libncurses are all installed and up to date.
2. Create a directory for the GnollHack repository (`mkdir [directory path of your GnollHack repository]`).
3. Move into your GnollHack repository with `cd [directory path of GnollHack repository]`.
4. Download the sources from GitHub using `git clone https://github.com/hyvanmielenpelit/GnollHack.git`.
5. Make setup.sh readable and executable with `sudo chmod a+rx ./sys/unix/setup.sh`.
6. Run setup.sh with `sudo ./sys/unix/setup.sh ./sys/unix/hints/linux-debug` to create a makefile in the main GnollHack directory.
7. Compile GnollHack with `sudo make install -B`. This compiles GnollHack into /gnh directory (under the root directory).
8. Finally, `cd /gnh` and type `sudo chmod -R a+rw *` to have all necessary read and write permissions.
9. You should be now able to play GnollHack by typing `./gnollhack`.

## Windows (ASCII)
(Note that the graphical version does not compile without the png tilemap and FMOD sound banks, which are not part of the repository.)
1. Make sure Visual Studio 2019 is installed and up to date.
2. Start Visual Studio and go to File->Clone Repository... In "Repository location" text box, write `git clone https://github.com/hyvanmielenpelit/GnollHack.git` and in "Path" text box, write the the directory of your GnollHack repository. (If it is several levels beneath an existing directory, you may want to create this directory in advance.)
3. Click "Clone" to download the sources from GitHub.
4. Open GnollHack.sln from [directory path of your GnollHack repository]/win/win32/vs2017 in Visual Studio.
5. In Solution Explorer, right-click on GnollHack solution and select Properties at the end of the pop-up menu. This opens a window entitled "Solution 'GnollHack' Property Pages". In the list box on the left, select Configuration Properties/Configuration. A table of projects in the solution should appear. In Build column, untick GnollHackW and GnollHackXW from being built, unless you have the requisite tilemap and FMOD sound banks.
6. Build GnollHack using Build->Run Code Analysis on Solution.
7. You should now be able to find GnollHack.exe at [directory path of your GnollHack repository]\bin\Debug\x64. Double-click on it to play.

