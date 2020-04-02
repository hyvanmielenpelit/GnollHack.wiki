Curses interface is an alternative user interface for GnollHack, which

- Adds multiple info text lines, and thus there is no need anymore to press enter continuously to get rid off long messages.
- Supports arrow keys for movement on public servers.
- Adds a support for permanent inventory on the right hand side of the screen.
- Adds a support for popup dialogs.

This is a guide how to get it working on public servers using **Ubuntu Linux Terminal** for SSH.

## 1. Increase the Size of the Terminal Window to 120x33 or so.
Increase the size of your terminal to 120x33 or so by dragging its border.

## 2. Set the Options to Curses interface defaults on the Public Server
Login to the public server using the `ssh` command. After you have logged in, select 'd' to set defaults (don't mind that the screenshot is from Windows):

![Server Options](https://images.gnollhack.com/wiki/Curses/curses-defaults-red.png)

Then, select 'c' to set the options to the Curses interface defaults (don't mind that the screenshot is from Windows):

![Server Options](https://images.gnollhack.com/wiki/Curses/curses-defaults-2-red.png)

## 3. Modify symset to default in Options
Next, edit options by pressing 'o' in the main menu and change `symset` to `default` (or `curses`; they are the same). It is set to `IBMgraphics` by default. So change it to:

`OPTIONS=default`

![Set symset to curses in options](https://images.gnollhack.com/wiki/Curses/curses-linux-symset-default.png)

## 4. Everything Works

Now, you can play the game and the arrow keys work for movement and everything looks pretty!

![It works on Linux](https://images.gnollhack.com/wiki/Curses/curses-linux-works.png)


## 5. Solving a Rendering Problem

If your terminal does not render the Curses interface correctly, you need to update your Linux installation and the Terminal app to the latest version. Things are working at least on **GNOME Terminal 3.28.2 using VTE version 0.52.2**. You can check your terminal version in Help → About in the menu.

Alternatively, you can set your `TERM` variable to `gnome`, `gnome-256color` or `xterm-color` before starting an SSH connection. You can do it like this in the Terminal prompt:

`TERM=gnome`
