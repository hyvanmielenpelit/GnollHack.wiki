# GnollHack
![GnollHack Logo](https://hyvanmielenpelit.fi/media/1555/gnollhack-icon-v2-256.png)

A [NetHack](https://www.nethack.org/) variant developed by [Sound Mind Games](https://soundmindgames.org), a non-profit association based in Finland.

## Highlights
* **[[Improved Graphical Interface]]** — Large 64x96 tiles with many advanced features.
* **[[Animations]]** — All characters have attack and kick animations, and spellcasters have also spell casting animations. Spell effects and traps have been animated.
* **[[Advanced Sound System]]** — Over 1100 game sounds that are played using FMOD and an internal sound set system.
* **[[Voice Acting]]** — Voice acting for various game characters and relevant game events.
* **[[Gameplay Improvements]]** — New magic system, new wearable slots, new mythic property system for items (prefixes and suffixes), new weapon quality classes, all item commands accessible from the inventory menu, in-game information for items and monsters, new status lines showing pet information, and a huge number of quality-of-life improvements, such as a pet pathing algorithm.

See [[Detailed Features]] for more information. You may also want to read [[How GnollHack differs from NetHack]].


## Download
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

## Choosing the Right Difficulty Level
* **Very Easy** — You are new to GnollHack, NetHack, and roguelikes in general
* **Easy** — You are new to GnollHack but have some experience with other roguelikes
* **Medium** — You are new to GnollHack but you have some experience with NetHack
* **Hard** — You have some experience with GnollHack or you have lots of experience with NetHack
* **Expert** – You have lots of experience with GnollHack or you are a NetHack professional
* **Master** — You are a GnollHack professional
* **Grand Master** — You are a GnollHack professional looking for ultimate challenge

## Build Instructions
[[Build Instructions]] — Find out how to build GnollHack from source.

## Sponsor Development
<a href="https://soundmindgames.org"><img src="https://images.gnollhack.com/wiki/sponsor-button.png"></a>


## Tutorials
[[Starting Guide for Beginners]] — Familiarize yourself with the basics of GnollHack.

[[Starting Guide for NetHack Veterans]] — How to play GnollHack, if you already know NetHack.

[[Keyboard Commands]] — See this guide for the basic keyboard command information as well as to familiarize yourself with what commands are different from NetHack. Good for pros and beginners alike.

[[Quick Guide to Text-Based User Interface]] — A quick look to the basics of the traditional text-based user interface, also called TTY or ASCII graphics.

## Public Servers
You can play the ASCII version of GnollHack on public servers through SSH:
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


### Unicode Support

You can set `OPTIONS=symset:UnicodeGraphics` in the options file to enable Unicode support in GnollHack. You must use TTY interface for playing. Curses interface does not support Unicode at the moment. This allows you to use UTF-8 encoding in your terminal. This can be helpful when your terminal does not support CP437.


### Arrow key support for TTY

If you want to use arrow keys while playing with TTY graphics (especially using UnicodeGraphics), you can set `enablettyarrowkeys` in the options file or activate it through Options (O). This has a drawback that you need to press ESC twice to register the ESC key. Luckily, you need to do it seldom in GnollHack.


## Discussion Forum
[GnollHack Discussion Forum](https://community.soundmindgames.com/forums/gnollhack.18/) — Discuss GnollHack in our discussion forum.

## Discord Server
[GnollHack Discord Server](https://discord.gg/qgz4JQm) — Chat about GnollHack