## Steamworks SDK Setup

- Download Steamworks SDK ZIP from Steamworks website:
    - https://partner.steamgames.com/downloads/list
- Create `C:\Steamworks` directory.
- Unzip SDK files to `C:\Steamworks`.

## Main Game

1. Update `Platforms\Windows\Package.appxmanifest`:
    - Check that **Packaging** → **Package Name** is `Hyvnmielenpelitry.889864DD5340` (**Identity** → **Name** in XML).
    - Change **Packaging** → **Version** to the right number (**Identity** → **Version** in XML).
2. Update GnollHack Library **Build Number** in the `patchlevel.h`.
3. Ensure that `WindowsPackageType` is `None` in GnollHackM.csproj. This will build an unpackaged version.
4. Delete GnollHackM's `bin` and `obj` directories.
5. Build a Release version of GnollHackM.
6. Delete files in Steamworks' `tools\ContentBuilder\content` directory and copy the published files there.
7. Edit Steamworks' `tools\ContentBuilder\scripts\gnollhack.vdf` and add a meaningful description there (it's like a build commit message).
8. Check that `tools\ContentBuilder\build_gnollhack.bat` contains your Steamworks user name and password. If not, add them there.
9. Open Terminal in Steamworks' `tools\ContentBuilder` folder.
10. Run `tools\ContentBuilder\build_gnollhack.bat` there.
    - You may need to enter Steam Guard code from your email before proceeding.

### Notes

You get `tools\ContentBuilder\scripts\gnollhack.vdf` and `tools\ContentBuilder\build_gnollhack.bat` from the dev team.


## Playtest Version

1. Update `Platforms\Windows\Package.appxmanifest`:
    - Change **Packaging** → **Package Name** to `Hyvnmielenpelitry.889864DD5340.Playtest` (**Identity** → **Name** in XML).
    - Change **Packaging** → **Version** to the right number (**Identity** → **Version** in XML).
2. Update GnollHack Library **Build Number** in the `patchlevel.h`.
3. Ensure that `WindowsPackageType` is `None` in GnollHackM.csproj. This will build an unpackaged version.
4. Delete GnollHackM's `bin` and `obj` directories.
5. Build a Release version of GnollHackM.
6. Delete files in Steamworks' `tools\ContentBuilder\content` directory and copy the published files there.
7. Edit Steamworks' `tools\ContentBuilder\scripts\playtest_gnollhack.vdf` and add a meaningful description there (it's like a build commit message).
8. Check that `tools\ContentBuilder\build_playtest_gnollhack.bat` contains your Steamworks user name and password. If not, add them there.
9. Open Terminal in Steamworks' `tools\ContentBuilder` folder.
10. Run `tools\ContentBuilder\build_playtest_gnollhack.bat` there.
    - You may need to enter Steam Guard code from your email before proceeding.
11. Update `Platforms\Windows\Package.appxmanifest`:
    - Change **Packaging** → **Package Name** back to `Hyvnmielenpelitry.889864DD5340` (**Identity** → **Name** in XML).

### Notes

You get `tools\ContentBuilder\scripts\playtest_gnollhack.vdf` and `tools\ContentBuilder\build_playtest_gnollhack.bat` from the dev team.