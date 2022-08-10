## Sound Bank Verification

GnollHack Android and iOS verify the sound banks on app start up. If you get error popups when the app starts and sounds don't play in the game, you have a **mismatch between installed mobile sound banks and the verification info in [ghsettings.json](https://github.com/hyvanmielenpelit/GnollHack/blob/master/win/win32/winclisrv/GnollHackClient/GnollHackClient/Assets/ghsettings.json)** file. (It is found under the **Assets** directory in the **GnollHackClient** project.) The sound banks can be older or newer than what is listed in the repository. In any case, you need to get new sound bank files or update the right information to the **ghsettings.json** file. 

## Updating Right Information

You need to get the sound banks' **SHA256 fingerprints** (using [7-zip](https://www.7-zip.org/), for example) and put them into **[ghsettings.json](https://github.com/hyvanmielenpelit/GnollHack/blob/master/win/win32/winclisrv/GnollHackClient/GnollHackClient/Assets/ghsettings.json)** file under the **Assets** directory in the **GnollHackClient** project. Additionally, you need to update also the sound banks' file sizes.