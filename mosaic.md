# Rusty Mosaic privacy policy

Own Apps | Effective December 29, 2026

Mosaic lists visible windows by title and executable name so you can choose
dashboard sources. Windows Graphics Capture reads selected windows, not the
entire desktop. Mosaic uses their frames in memory to show live crops. A crop
is relative to the window, not its contents. Switching tabs, scrolling or
changing documents can expose private information.

**Storage.** Mosaic automatically saves layout names, labels, crops, tile
positions, window titles, executable names, window handles, process and
thread IDs and process start times in `layouts.json`. These details let
Mosaic resume the last dashboard if the same windows are still open. Titles
can identify documents or sites. The file, appearance settings and a session
lock stay in your Windows profile under account permissions, without extra
app encryption.

**Sharing.** Mosaic does not save captured frames, record audio or send
dashboard data to Own Apps or advertisers. Anyone viewing your screen can
see the displayed tiles.

**Controls.** Pause stops dashboard capture, not a crop preview you open.
Close Mosaic to stop all feeds. Remove tiles or delete layouts to remove
their saved details. To clear all layouts, reset the Store app in Windows
settings if available. For a portable installation, close Mosaic and delete
`%LOCALAPPDATA%\Mosaic\layouts.json` and any `layouts.json.pending` left
by an interrupted save.

[Support and privacy questions](README.md#support)
