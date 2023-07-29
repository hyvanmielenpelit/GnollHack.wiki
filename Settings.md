**Android and iOS only.**

## Simple Command Layout
- Off: Advanced Command Layout
    - Shows two rows of commands in bottom of the game screen.
    - Shows extra commands in more commands.
    - Shows Travel Mode and Alternate Zoom Mode buttons in the upper right corner of the game screen.
- On: Simple Command Layout _(Default)_
    - Shows one row of commands in the bottom of the game screen.
    - Shows only most important extra commands in more commands.
    - Hides Travel Mode and Alternate Zoom Mode buttons in the upper right corner of the game screen.

## Graphics
- Tiles: Shows the game graphics. _(Default)_
- ASCII: Shows the game in text (ASCII graphics).

## Cursor Style

_(ASCII graphics Only)_

Determines the way how the player character is identified in the game.

- Green Block _(default)_
- Blinking Underline

## Max FPS

Options range from 20 FPS to 120 FPS. _Default: 60._

Determines the max refresh rate of the game. This can be used to save battery or to make the game smoother.

## Messages

Options range from 1 to 50. _Default: 5._

Determines the number of messages shown in the bottom left corner of the screen.

### Show All

???

## Hide Navigation

Determines whether to hide the operating system navigation buttons in the bottom of the screen. _(Default: On)_

## Hide Status Bar

- Off: Shows the top status bar of the operating system. 
- On: Hides the top status bar of the operating system. _(Default)_

## Silent Mode

- Off: Plays game sounds and music. _(Default)_
- On: Disables game sounds and music.

## Default Auto-Center

- Off: The Auto-Center button in the game screen is disabled by default.
- On: The Auto-Center button in the game screen is enabled by default. _(Default)_

## Grid

- Off: Does not show the grid. _(Default)_
- On: Shows grid lines in the game for easier tile position discernment.

## Hit Point Bars

- Off: Does not show hit point bars. _(Default)_
- On: Shows hit point bars under the player character, NPCS, pets, and monsters.

## Classic Status Bar

- Off: Shows the modern graphical game status bar in the game. _(Default)_
- On: Shows the game status bar in text in the NetHack style.

## Show Status Screen

- ???

## Show Pets

- Off: Does not show pet icons in the top of the game screen (under the game status bar).
- On: Shows pet icons in the top of the game screen (under the game status bar).

## Pet Rows

Options range from 1 to 4. _Default: 2._

Determines how many rows of pet icons are allowed in the top of the screen.

## Orbs

Determines if health and mana orbs are shown in the top left corner of the screen. _(Default: On)_

## Show Max Hit Points

Determines if maximum hit points are shown under the current hit points in the health orb. _(Default: Off)_

## Show Max Mana

Determines if maximum mana is shown under the current mana in the mana orb. _(Default: Off)_

## Player Mark

Determines if a green targeting icon is displayed above the player character. _(Default: Off)_

## Targeting

Determines if a red targeting icon is display above hostile monsters. _(Default: Off)_

## Walk Arrows

Determines if there are walk arrows when Travel Mode is disabled. _(Default: On)_

## Lighter Unlit Areas

Determines the shading level of unlit areas. _(Default: On)_
- On: Lighter
- Off: Darker

## Draw Wall Ends

Determines if the game draws wall end graphics. Can be disabled to save processor time. _(Default: On)_

## Volume

- Master Volume — Changes the volume of all sounds and music
- Music Volume — Changes the volume of music
- Ambient Volume — Changes the volume of ambient sounds
- Dialogue Volume — Changes the volume of voice overs
- Effects Volume — Changes the volume of sound effects
- Interface Volume — Changes the volume of interface sounds, such as button clicks

## Developer Mode

Activates [[Developer Mode]], which does the following things:

- Enables choosing of [[Wizard Mode]].
- Enables editing of the [[options]] file.

_Default: Off._

## Show Memory

Shows the current managed memory usage on the game screen. _(Default: Off)_

## Show FPS

Shows the current FPS on the game screen. _(Default: Off)_


## Game GPU Acceleration

Enables and disables the GPU acceleration of the game. If disabled, the game uses CPU for rendering graphics.

_(Default: On)_

Note that GPU acceleration can cause crashes on some systems.


## Load Sound Banks

Determines if FMOD sound banks are loaded. Can be disabled to save memory. However, if disabled, the game will have no sounds.

_(Default: On)_


## Streaming Bank to Memory

Determines if streaming sound banks are loaded to memory.

- Off: Streaming sound banks are streamed from inside the AAB file (or wherever it is unpacked). This uses less memory. _(Default)_
- On: Streaming sound banks are read to memory and streamed from there. This uses more memory, which can lead to out-of-memory crashes.

## Streaming Bank to Disk

Determines if streaming banks are copied to the disk.

- Off: Streaming sound banks are streamed from inside the AAB file (or wherever it is unpacked). This uses less storage space. _(Default)_
- On: Streaming sound banks are copied to the storage and streamed from there. This uses consideraebly more storage space, since streaming banks are large in size.

## Allow Ghost Levels

Determines if the game uses so called bones files of dead characters. _(Default: Off)_

## Post Game Status

If enabled, the game will send live reports to a Discord server channel about important events in a game.

_(Default: Off)_

### Webhook Link

The link used to send the game status updates. If empty, status updates are sent to the **player-log** channel of the GnollHack Discord server.

_(Default: Empty)_

## Post Diagnostic Data

If enabled, diagnostic data about the game is sent to a private channel of the GnollHack Discord server. _(Default: Off)_

## Use HTML Dumplogs

- Off: The game writes a plain text dumplog at the end of a game.
- On: The game writes a HTML dumplog at the end of a game. _(Default)_

## Use Single Dumplog

- Off: The game writes both plain text and HTML dumplogs.
- On: The game writes only the selected dumplog (plain text or HTML). _(Default)_
