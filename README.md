# Glint

Screenshots, GIFs and text from your screen. A small, fast replacement for Lightshot on Windows.

![Glint with an area selected, numbered steps, an arrow and a hidden booking code](docs/glint.png)

It is one file of under 800 KB, and uses 2 to 3 MB of memory while it waits in the tray.

## Download

Get `Glint-Setup.exe` from the [latest release](https://github.com/xrouk/Glint/releases/latest). `Glint.exe` is the same app without installing. You need 64-bit Windows 10 (version 1809) or 11.

Glint isn't code-signed, so Windows may warn you the first time: click **More info**, then **Run anyway**.

Only one app can own Print Screen, so close Lightshot first. Glint takes over by itself within a few seconds. It also turns off Windows' own Print Screen shortcut, the one that opens the Snipping Tool. A switch in the settings turns that back on, and so does uninstalling Glint.

## Keys

| Key | What it does |
|---|---|
| Print Screen | Capture an area, or click a window |
| Hold Print Screen | Record a GIF. Press it again to stop |
| Ctrl + Print Screen | Copy text from the screen |
| Shift + Print Screen | Save the whole screen |

If holding the key does nothing on your keyboard, tap it twice instead.

## What's in it

- **Draw on captures**: pen, highlighter, line, arrow, rectangle, ellipse, text, numbered steps, and a tool that hides details.
- **GIFs** are written while you record and only store what changed. You can pause, and the finished file is copied, ready to paste.
- **Text** is read by Windows itself, on your PC, in the languages you have installed. Very small text can come out with mistakes. The text is copied and opens in a small window that stays until you close it, where you can change it, copy a part or search the web.
- **Pin** a capture on top of everything. Scroll to resize it, double-click to close it.
- **Colors**: press C before selecting to copy the color under the mouse.

Glint sends nothing anywhere by itself. "Search the web" opens a Google search in your browser, and "Check for updates" in the About window gets the newest version from GitHub, both only when you click them.

## Updates

**Settings > About > Check for updates** downloads a newer version, puts it in place and restarts Glint. It only installs files that carry the same signature as below, for exactly that version.

The popup after copying or saving and the window with copied text each have their own switch in the settings. Problems are still shown.

## Administrator rights

Glint runs as administrator so that its keys also work while an administrator's app is in front. The installed copy lives in Program Files and is started by a scheduled task named Glint, without a prompt each time. The portable copy asks when you open it. Folders and web pages open with your everyday rights.

## Check your download (optional)

Releases are signed with [Minisign](https://jedisct1.github.io/minisign/). Download the `.minisig` file next to the app, then run this in the same folder:

```powershell
minisign -Vm Glint-Setup.exe -P RWQ9bjPMRHW04jNxwyYVgj0fC3pnvl5ZGeBQsmjgCikin5GqRhwuuZo3
```

It should say `Signature and comment signature verified`. The same public key is in [minisign.pub](minisign.pub).

## License

Glint is free to download and use, but it is not open source: the source code is not published, and all rights are reserved.

Made by Rouk using Claude.
