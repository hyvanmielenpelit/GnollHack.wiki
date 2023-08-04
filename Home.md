# GnollHack

![GnollHack Logo](https://hyvanmielenpelit.fi/media/1555/gnollhack-icon-v2-256.png)

A [NetHack](https://www.nethack.org/) variant developed by [Sound Mind Games](https://soundmindgames.org), a non-profit association based in Finland.

## Overview

GnollHack is aimed at making NetHack more beginner-friendly while at the same time trying to keep the game interesting for veterans, especially in the late game. Therefore, GnollHack introduces:

- Difficulty Levels
- Graphics
- Animations
- Sounds
- Music
- Voice Overs
- Mobile touch-based UI on Android and iOS


## Highlights

* **[[Improved Graphical Interface]]** — Large 64x96 tiles with many advanced features. Monsters can be up to 192x192 pixels in size.
* **[[Animations]]** — All characters have attack and kick animations, and spellcasters have also spell casting animations. Spell effects and traps have been animated.
* **[[Advanced Sound System]]** — Over 1100 game sounds that are played using [FMOD](https://www.fmod.com/) and an internal sound set system.
* **[[Voice Acting]]** — Voice acting for various game characters and relevant game events. The game features 97 voice actors in 110 roles and over 5000 voice over lines.
* **[[Gameplay Improvements]]** — New magic system, new wearable slots, new mythic property system for items (prefixes and suffixes), new weapon quality classes, all item commands accessible from the inventory menu, in-game information for items and monsters, new status lines showing pet information, and a huge number of quality-of-life improvements, such as a pet pathing algorithm.
* **[[Platform Support]]** — Android, iOS, Windows, and Linux.

See [[Detailed Features]] for more information. You may also want to read [[How GnollHack differs from NetHack]].

## Sections

- **[[Download]]** — Downloading GnollHack and installation instructions
- **[[Choosing the Right Gameplay Mode]]** *(Mobile Only)*
- **[[Choosing the Right Difficulty Level]]**
- **[[Gameplay Information]]**
- **[[Tutorials]]** _(for keyboard-based versions)_
- **[[Game Configuration]]**
- **[[Public Servers]]**
- **[[Development Information]]**
- **[[Community]]**
- **[[Privacy Policy]]**
- **[[Credits]]**

## Download
### Android

<a href="https://play.google.com/store/apps/details?id=com.soundmindentertainment.gnollhack"><img alt="Get it on Google Play" src="https://images.gnollhack.com/android/google-play-badge-nospacing.png" height="80" /></a>

Google Play and the Google Play logo are trademarks of Google LLC.

- View [[Supported Android Devices]].
- [[Android Releases]] — Rollback to a previous release here.
- [[Game performance in CPU rendering on Android devices]] — Discover how fast GnollHack renders on CPU.
- If the game won't start and presents a black screen, please go to Android's **Settings → Accessibility → Visibility Enhancements** and disable **Remove Animations**.​ *(This problem is exclusive to Samsung Galaxy phones and tablets.)* 
- [Mobile Version Troubleshooting](https://community.soundmindgames.com/threads/technical-problem-troubleshooting-android-ios.68/) – What to do in the case of crashes and other problems.

### iOS
<a href="https://apps.apple.com/app/gnollhack/id1626979951" style="height:80px;"><img alt="Download on the App Store" src="https://user-images.githubusercontent.com/16661034/226737460-9a57591a-9ca6-4a01-ae4e-14ed454c3d02.jpg" height="80" /></a>

- Requires 3 GB RAM but may work with 2 GB RAM. View [[supported iPhones and iPads]].
- Please [[enable Share iPhone/iPad Analytics with App Developers]] to share crash logs with us.
- [[iOS Releases]] — Rollback to a previous iOS release here.
- [[Game performance in CPU rendering on iPhones and iPads]] — Discover how fast GnollHack renders on CPU.
- [Mobile Version Troubleshooting](https://community.soundmindgames.com/threads/technical-problem-troubleshooting-android-ios.68/) – What to do in the case of crashes and other problems.

### Windows Binaries (64-bit)
<a href="https://github.com/hyvanmielenpelit/GnollHack/releases"><img src="https://images.gnollhack.com/wiki/download-button2.png"></a>

### macOS and Linux
You must use [Wine](https://www.winehq.org/) or [PlayOnMac](https://www.playonmac.com/en/) to run the Windows program. We are investigating possibilities of porting the graphical user interface code to Linux and macOS.

## Installation Instructions
### Windows 64-bit
1. Download the **zip file** attached to the latest release.
2. Unzip it to a folder on your computer.
3. Click GnollHackW.exe to play.

### macOS and Linux
Install [Wine](https://www.winehq.org/) or [PlayOnMac](https://www.playonmac.com/en/) to run the Windows program, and then follow Windows instructions.

## Choosing the Right Gameplay Mode *(Mobile Only)*

There are two toggles in the mobile user interface that control in what mode you will play your game:
1. **Classic Mode toggle**
    - **Off:** Character resurrects at the starting altar or another checkpoint upon dying
    - **On:** Character dies permanently
2. **Casual Mode toggle**
    - **Off:** Saved games are deleted upon loading *(cannot load saved games multiple times)*
    - **On:** Saved games are *not* deleted upon loading *(can load saved games multiple times)*

Thus, there are four different gameplay modes in the mobile version of the game. They are named as follows:

1. **[[Modern Mode]] (M)** 
    - **Classic Mode toggle:** Off
    - **Casual Mode toggle:** Off
2. **[[Classic Mode]]**
    - **Classic Mode toggle:** On
    - **Casual Mode toggle:** Off
3. **[[Casual Mode]] (C)**
    - **Classic Mode toggle:** Off
    - **Casual Mode toggle:** On
4. **[[Casual-Classic Mode]] (R)**
    - **Classic Mode toggle:** On
    - **Casual Mode toggle:** On

Additionally, one can also activate **[[Wizard Mode]] (W)** for debugging purposes.


## Choosing the Right Difficulty Level

GnollHack has 7 [[difficulty levels]]:

* [[Standard]] — You are new to GnollHack
* [[Experienced]] — You have some experience with GnollHack
* [[Adept]] — You are averagely experienced in GnollHack
* [[Veteran]] — You have lots of experience with GnollHack
* [[Expert]] – You are expert at GnollHack
* [[Master]] — You are a GnollHack professional
* [[Grand Master]] — You are a GnollHack professional looking for ultimate challenge

If you are new to GnollHack and NetHack, we recommend starting with the **[[Standard]] difficulty**.

If you are a NetHack veteran but new to GnollHack, we recommend starting with a difficulty between **[[Experienced]]** and **[[Expert]]**. Easier difficulties allow you to learn new mechanics and mitigate some of the additional hardships that come from not being familiar with them. Even though the **[[Expert]] difficulty** has an unadjusted combat difficulty, it can feel more intense than NetHack especially in the end game. Therefore, starting with one of the easier difficulties can be a good choice until you become familiar with the new mechanics in GnollHack.

### Minimum Difficulty

If you are playing the ASCII version of GnollHack on [public servers](#public-servers) and you want your game to be registered for a tournament or a scoreboard, please set the difficulty to at least the following level:

* **[NetHack Scoreboard](https://nethackscoreboard.org/):** [[Expert]]
* **[JunetHack](https://junethack.net/):** [[Standard]]

*Information based on the situation on 6th June, 2023.*


## Gameplay Information

### Starting the Game
* [[Character Classes]] — Learn about character classes in GnollHack. They are called **roles** in NetHack.
* [[Races]] — Learn about races in GnollHack.
* [[Alignments]] — Learn about alignments in GnollHack.
* [[Difficulty Levels]] — See more information about difficulty levels.

### Character Stats
* [[Attribute Scores]] — Learn about what strength, dexterity, constitution, intelligence, wisdom, and charisma do.
* [[Skills]] — Learn about skills in GnollHack.
* [[Status Bar]] — Learn about what different acronyms and symbols mean in the status bar.

### Items
* [[Items]] — Learn about items in GnollHack.
* [[Artifacts]] — GnollHack artifacts.
* [[Exceptional, Elite, Celestial, Primordial, and Infernal Weapons]] — Learn about weapon quality modifiers.
* [[Exceptional, Elite, Celestial, Primordial, and Infernal Armor]] — Learn about armor quality modifiers.
* [[Mythic and Legendary Items]] — Everything about mythic and legendary items.
* [[Object Materials]] — Learn more about object materials in GnollHack.

### Spell Casting
* [[Spell Casting]] — Learn about how spell casting works in GnollHack.
* [[Maximum Mana]] — Learn about which things contribute to the maximum mana.
* [[Spells]] — Learn about spells and magic schools in GnollHack.

### Monsters
* [[Monsters]] — Learn about monsters in GnollHack.

### Dungeon Features
* [[Fountains]] — Learn about new fountain types in GnollHack.

### Frequently Asked Questions
* [[How to Cure Various Conditions]] — For example, mummy rot and stoning.
* [[Changing Between Two Sets of Weapon and Shield]] — Using Swap Weapons and Handedness commands.

### Gameplay Tips
* [[Tips for the Modron Planes]] — How to complete the Modron planes.

### Advanced Topics
* [[Resistances and Saving Throws]] — Learn about how resistances and saving throws work in GnollHack.
* [[Scoring]] — Learn about the scoring system in GnollHack.
* [[Wishing Guide]] — Wishing rules for new items in GnollHack.


## Tutorials _(for keyboard-based versions)_
These tutorials pertain to the **text-based (ASCII) version** and the **Windows GUI version** of GnollHack. Some information in them, though, is relevant to the mobile versions of the game.

* [[Starting Guide for Beginners]] — Familiarize yourself with the basics of GnollHack.
* [[Starting Guide for NetHack Veterans]] — How to play GnollHack, if you already know NetHack.
* [[Keyboard Commands]] — See this guide for the basic keyboard command information as well as to familiarize yourself with what commands are different from NetHack. Good for pros and beginners alike.
* [[Quick Guide to Text-Based User Interface]] — A quick look to the basics of the traditional text-based user interface, also called TTY or ASCII graphics.


## Game Configuration

* [[Options]] — You can configure GnollHack via the NetHack-style Options file. On Android and iOS, you need to enable Developer Mode to do this.
* [[Settings]] — Android and iOS clients have also settings, which can be used to configure the game.


## Public Servers
You can play the text version of GnollHack on public servers over SSH. Two types of servers are available:
* [[GnollHack Servers]] — We have proprietary GnollHack servers for a streamlined online play experience.
* [[Hardfought Servers]] — GnollHack is also available on Hardfought servers, which host most NetHack variants.

### SSH Clients
You need an SSH client to connect to the servers. You can use [PuTTY](https://www.putty.org/) on Windows. On macOS and Linux, you can use the Terminal `ssh` command.

## Development Information
### Overview

* [[Repository Structure]]

### Linux Development Machine + Linux Build Target

* [[Build Instructions for ASCII Version on Linux]]

### Windows Development Machine + Windows, Android and iOS Development Targets

* [[Build Instructions for ASCII Version on Windows]]
* [[Build Instructions for Windows GUI Version on Windows]]
* [[Build Instructions for Android Version on Windows]]
* [[Android Version Building Checklist]]
* [[Build Instructions for iOS Version on Windows]]

### Miscellaneous Info

* [[Debugging Linux Version in WSL using Visual Studio Code]]
* [[Release Checklist]]
* [[Mobile Version Development]] — The technologies and the history of the mobile version of GnollHack.

## Community
* [GnollHack Discord Server](https://discord.gg/cQuExnzUQy) — Chat about GnollHack
* [GnollHack Discussion Forum](https://community.soundmindgames.com/forums/gnollhack.18/) — Discuss GnollHack in our discussion forum.
* [[Share Your Progress to Discord Server Channel]] — Mobile clients can share your progress to Discord.

## Privacy Policy
* [[GnollHack Android App Privacy Policy]]
* [[GnollHack iOS App Privacy Policy]]

## Credits
* [GnollHack on IMDB](https://www.imdb.com/title/tt20859530/)
* [Credits file in the repository](https://github.com/hyvanmielenpelit/GnollHack/blob/master/dat/credits)
* [Credits file for the mobile version in the repository](https://github.com/hyvanmielenpelit/GnollHack/blob/master/dat/xcredits)