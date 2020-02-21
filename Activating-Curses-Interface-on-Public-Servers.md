Curses interface is an alternative user interface for GnollHack. It also supports arrow keys for movement on public servers.

This is a guide how to get it working on public servers using an SSH client.

## 1. Set Remote Character Set to CP437 in the SSH client
First, you need to set the **remote chatacter set** to CP437 on your SSH Client. If you are using PuTTY, you can set Window → Translation → Remote Character Set to "CP437".

![Normal SSH](https://images.gnollhack.com/wiki/IBMGraphicsWithPuTTY/PuTTYWindowTranslation.png)

If you are using the terminal on macOS or Linux, you can follow [these instructions](https://nethackwiki.com/wiki/IBMgraphics).

## 2. Increase the size of the SSH window to at least 110x32
Next, you need to increase the size of the SSH terminal window. Let's make it 110x32. Below is an example how to do it in PuTTY:

![SSH Window Size](https://images.gnollhack.com/wiki/Curses/putty-window-size.png)

You can also use higher numbers according to your liking, for example, 120x34, or even more, whatever can fit on your screen.


## 3. Adjust the terminal font
Next, you can adjust the terminal font and its size to fit your needs. **Consolas** is a good choice for a font and it works well with 10, 12, and 16 pixels sizes. In PuTTY, you can set the font size in Window → Appearance. Below is an example of this using the font size 16:

![Terminal Font Size](https://images.gnollhack.com/wiki/Curses/putty-font-1b.png)

![Terminal Font Size 2](https://images.gnollhack.com/wiki/Curses/putty-font-2b.png)


## 4. Save settings
Next, save the session settings. Here's an example how to do it with PuTTY:

![Save Settings](https://images.gnollhack.com/wiki/Curses/putty-save-settings-2.png)


## 5. Modify the Options on the Public Server
Login to the public server. After you have logged in, select 'o' Edit options in your starting screen.

![Server Options](https://images.gnollhack.com/wiki/Curses/server-options.png)

Then add the following lines at the end of the configuration file:
```
OPTIONS=windowtype:curses
OPTIONS=IBMgraphics
OPTIONS=term_cols:110
OPTIONS=term_rows:32
OPTIONS=popup_dialog
OPTIONS=petattr:i
OPTIONS=guicolor
OPTIONS=perm_invent
```

If you use higher column and row counts, please adjust `term_cols` and `term_rows` accordingly.

Use Ctrl-O to save the file and Ctrl-X to exit the editor.


## 6. It works
Now play the game.

![Curses Works](https://images.gnollhack.com/wiki/Curses/curses-works2.png)

And also the arrow keys work for movement!