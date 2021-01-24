# GnollHack
![GnollHack Logo](https://hyvanmielenpelit.fi/media/1555/gnollhack-icon-v2-256.png)

A [NetHack](https://www.nethack.org/) variant developed by [Sound Mind Games](https://soundmindgames.org), a non-profit association based in Finland.

## Highlights
* **Improved graphical interface** — Large 64x96 tiles with support for animations and displaying several tiles on the top of each other.
* **Advanced sound system** — Over 700 game sounds that are played using FMOD and an internal sound set system.
* **Gameplay improvements** — New magic system, new wearable slots, new weapon quality classes, in-game information for items and monsters, new status lines showing pet information, and a huge number of quality-of-life improvements.

## Improved Graphical Interface
* **Tile layers** — Several layers (background, items, monsters, effects) drawable at the same square.
* **Animations** — Support for both stand animations (like moving fire) and action animations (such as attack with a sword swing). Also explosions, rays, and swallow graphics are animated.
* **Enlarged tiles** — Monsters, dungeon features (such as trees), and items (e.g., statues of large monsters) spanning overs multiple squares.
* **Dynamic tile update** — Tiles can be updated based on underlying item or monster statistics (such as chest being locked or not). There are also automatic drawing routines for more complicated operations, such as generating endings for walls and drawing weapon rack contents.
* **16 dungeon tilesets** — Supports up to 16 tilesets for differents parts of the dungeon, including dedicated tilesets for Gnomish Mines and Valley of the Dead.
* **New outdoor tiles** — Grass and ground to make outdoor maps look better.
* **Tile variations** — Each dungeon ("cmap") tile can have variations, such as dedicated tiles for differently aligned altars.
* **Condition graphics** — Small graphics drawn on the top of the player and monsters for various statuses, conditions, and buffs. 
* **Player character graphics** — Dedicated graphics for all player character types.
* **Female monster graphics** — Dedicated graphics for various female monsters.
* **Missile graphics** — Thrown and fired missile tiles are rotated to face the correct direction.
* **Artifact graphics** — Dedicated graphics for all artifacts.
* **Special effects** — Special effect graphics for spells, summoning, and teleportation.
* **Linked tile drawing** — Dedicated drawing system for linked tiles such as leash between the player and the leashed monster. Also, support for drawing tethered aklys, a chain for iron ball, and a long worm.

## Advanced Sound System
* **Large sound set** — Over 700 game sounds.
* **Spatial sounds** — Sound volume depends on the distance and obstacles between the sound source and the player.
* **Movable sound sources** — Support for movable sound sources, such as buzzing by killer bees.
* **Professional middleware** — Sounds played using FMOD, a sound system used also in games like World of Warcraft.
* **Internal sound sets** — Internal sound set code allowing for complex interactions, such as footsteps based on worn boots and floor material.

## Main Gameplay Features
* **A new spell system** — Use 'X' to mix spells, 'Z' to cast them, and 'Alt-z' to view their statistics and manage them. Most spells now use material components that need to be mixed in advance. Many spell components belong to a new reagents item class.
* **Over a hundred new spells** — Cast brand new high-level spells such as Wish, Time Stop, Disintegrate, Power Word Kill, and Black Blade of Disaster. See all of them [[here|Spells]].
* **Improved item and artifact system**. Wield the Sword of Holy Vengeance, wear an orichalcum full plate mail, shoot with a repeating crossbow, and feel the power of Yeenoghu's triple-headed flail or the Wand of Orcus. Or attempt to find the hobbit carrying the One Ring. There are over two hundred new items on the top of over hundred new spellbooks!
* **New wearable item slots** — You can now also wear a robe over your suit of armor underneath your cloak, as well as one pair of bracers and five miscellaneous magic items, but only one of each type. There are over ten different types of miscellaneous magic items, such as ioun stones that orbit around one's head and belts that feature powerful girdles that may imbue the wearer with giant strength. Minotaurs are very keen on the new nose rings!
* **Exceptional, elite, celestial, primordial, and infernal weapons** — Exceptional weapons deal double base damage, elite weapons deal triple base damage, and celestial, primordial and infernal weapons deal quadruple base damage. For example, an exceptional two-handed sword deals 4d6 to small creature and 6d6 to large creatures.
* **In-game item and monster information** — Gain all information about items by selecting them in the inventory (or pressing 'Alt-x'). Inspect monster statistics using wand of probing.
* **New status lines** - Supports up to 8 status lines, of which 5 last ones show pet hit points and conditions.
* **Improved ranged combat** — Launchers, such as bows and slings, add their damage to the fired missile. Also, changing weapons with 'x' does not require a turn, and you can swap a sword and a shield for a bow.
* **Improved two-weapon fighting** — Use a main-gauche or a spiked shield in your left hand. Or a sword with a pair of spiked silver gauntlets, striking also with your gloved left hand. You can now also dual-wield artifacts.
* **Improved skill system** — Consolidated some weapon skills and increased the skill cap to Grand Master for most skills. Weapon skills also increase your chance to score a critical hit (causing double damage).
* **Over a hundred new monsters**, such as the Otyugh and the Dracolich! Fight against improved enemies such as the marilith, a demoness that can now wield 6 different weapons and constrict you to death with her snake-like body.
* **Encounter system** — The game can generate encounters that have any mix of monsters. The difficulty of the encounter is always kept in balance!
* **Balanced all monsters** — No more out-of-difficulty encounters such as a group of soldier ants or a winged gargoyle!
* **Improved messaging** — The game reports damage caused by an attack, monster difficulty levels, item weights, the weight summary of inventory items, encumbrance levels, as well as experience gained from kills.
* **Improved chat system** — You can now talk to pets and monsters. For example, you can ask peaceful monsters to join your party, angered Mine Town guards to drop the charge for a fee, a priest to heal you, and a shopkeeper to identify your unknown items. Peaceful monsters are also more personal, with many of them having proper names that you can find out if you have a discussion with them.
* **5 Difficulty levels**, ranging from very easy to very hard.
* And of course, **Gnoll as a new race** — Gnolls can smell the freshness of food items and have their race-specific starting items. The more evil members of their kin worship demon lord Yeenoghu as their patron god. Woof! Sorry, Gnome, you have been removed as a race.

See [[Detailed Features]] for more information.


## Download
### Windows Binaries (64-bit)
<a href="https://github.com/hyvanmielenpelit/GnollHack/releases/download/4.1.0/GnollHack-4100-TechnologyDemo.zip"><img src="https://images.gnollhack.com/wiki/download-button2.png"></a>
<br />
(or visit https://github.com/hyvanmielenpelit/GnollHack/releases)

### macOS and Linux
You must use [Wine](https://www.winehq.org/) or [PlayOnMac](https://www.playonmac.com/en/) to run the Windows program. We are investigating possibilities of porting the graphical user interface code to Linux and macOS.

## Installation Instructions
### Windows 64-bit
1. Download the **zip file** attached to the latest release.
2. Unzip it to a folder on your computer.
3. Click GnollHackW.exe to play.

### macOS and Linux
Install [Wine](https://www.winehq.org/) or [PlayOnMac](https://www.playonmac.com/en/) to run the Windows program, and then follow Windows instructions.

## Building Instructions
### Linux (ASCII)
1. Make sure gcc, bison, flex, and libncurses are all installed and up to date.
2. Create a directory for the GnollHack repository (`mkdir [directory path of your GnollHack repository]`).
3. Move into your GnollHack repository with `cd [directory path of GnollHack repository]`.
4. Download the sources from GitHub using `git clone https://github.com/hyvanmielenpelit/GnollHack.git`.
5. Make setup.sh readable and executable with `sudo chmod a+rx ./sys/unix/setup.sh`.
6. Run setup.sh with `sudo ./sys/unix/setup.sh ./sys/unix/hints/linux-debug` to create a makefile in the main GnollHack directory.
7. Compile GnollHack with `sudo make install -B`. This compiles GnollHack into /gnh directory (under the root directory).
8. Finally, `cd /gnh` and type `sudo chmod -R a+rw *` to have all necessary read and write permissions.
9. You should be now able to play GnollHack by typing `./gnollhack`.

### Windows (ASCII)
(Note that the graphical version does not compile without the png tilemap and FMOD sound banks, which are not part of the repository.)
1. Make sure Visual Studio 2019 is installed and up to date.
2. Start Visual Studio and go to File->Clone Repository... In "Repository location" text box, write `git clone https://github.com/hyvanmielenpelit/GnollHack.git` and in "Path" text box, write the the directory of your GnollHack repository. (If it is several levels beneath an existing directory, you may want to create this directory in advance.)
3. Click "Clone" to download the sources from GitHub.
4. Open GnollHack.sln from [directory path of your GnollHack repository]/sys/win32/vc2017 in Visual Studio
5. In Solution Explorer, right-click on GnollHack solution and select Properties at the end of the pop-up menu. This opens a window entitled "Solution 'GnollHack' Property Pages". In the list box on the left, select Configuration Properties/Configuration. A table of projects in the solution should appear. In Build column, untick GnollHackW and GnollHackXW from being built, unless you have the requisite tilemap and FMOD sound banks.
6. Build the GnollHack using Build->Run Code Analysis on Solution.
7. You should now be able to find GnollHack.exe at [directory path of your GnollHack repository]\bin\Debug\x64. Double-click on it to play.

## Sponsor Development
<a href="https://soundmindgames.org"><img src="https://images.gnollhack.com/wiki/sponsor-button.png"></a>


## Getting Started
[[Starting Guide for Beginners]] — Familiarize yourself with the basics of GnollHack.

[[Starting Guide for NetHack Veterans]] — How to play GnollHack, if you already know NetHack.

[[Keyboard Commands]] — See this guide for the basic keyboard command information as well as to familiarize yourself with what commands are different from NetHack. Good for pros and beginners alike.

[[Quick Guide to Text-Based User Interface]] — A quick look to the basics of the traditional text-based user interface, also called TTY or ASCII graphics.

## Public Servers
You can play GnollHack on public servers through SSH:
* `play@server.gnollhack.com` (Ohio, USA)
* `play@eu-server.gnollhack.com` (Frankfurt, Germany)
* `play@au-server.gnollhack.com` (Sydney, Australia)

### SSH Clients
You can use [PuTTY](https://www.putty.org/) as the SSH client on Windows. On macOS and Linux, you can use the Terminal `ssh` command.

### Curses Interface
We recommend that you activate also the **Curses interface**. Here are instructions for the following operating systems:

- [[Windows|Activating Curses Interface on Public Servers]]
- [[macOS|Activating Curses Interface on Public Servers for macOS Terminal]]
- [[Linux|Activating Curses Interface on Public Servers for Linux Terminal]]

### Options
You should play GnollHack with at least 4 status lines. If you are using the Curses interface, we recommend setting the following in your options file:

`OPTIONS=autostatuslines,statuslines:4`

This will enable automatic adjustment of status lines for you, with a minimum of 4 status lines.

_The default GnollHack Curses Interface Options files have these settings set correctly._

### Watching Games
You can watch games on public servers live by clicking 'w' in the main menu. After that you can select a game, if there are any, and finally you can press 'r' to resize the terminal. When you want to quit watching the game, press 'q'.

Sometimes the games you watch do not look right, depending on the settings what the player is using. Here, you can find instructions how to make games look right.
- [[Solving Problems Watching Games Using PuTTY]] (Windows)

## Live Streaming Instructions

[[Live Streaming Instructions]] — If you want to live stream your GnollHack Tournament games, we have gathered some instructions on this page.

## Discussion Forum
[GnollHack Discussion Forum](https://community.soundmindgames.com/forums/gnollhack.18/) — Discuss GnollHack in our discussion forum.

## Discord Server
[GnollHack Discord Server](https://discord.gg/qgz4JQm) — Chat about GnollHack

## Beta Test Information
[[Beta Test Information Page|Beta Test]] — Here you can find information about what to test and how to report bugs.