# Rusty Stage privacy policy

Own Apps | Effective December 29, 2026

Stage reads window titles, executable names and process and window identifiers
to list sources. Windows Graphics Capture supplies frames of selected windows
for the console preview and a separate presentation output. Crops and masks
control what appears in the output. They do not stop capture of the source
or follow private text as it moves. Stage does not record audio or video.

**Storage.** Frames stay in memory. Stage automatically saves layout names,
labels, positions, crops, masks, visibility, pan and zoom in `layouts.json`
under Windows account permissions. It also keeps appearance settings and a
session lock. Captured titles, window connections and live status are not
saved. Reconnect sources after restarting.

**Sharing.** Stage does not transmit the presentation to Own Apps, advertisers
or an audience. Share only **Rusty Stage — Output** in your meeting or
streaming app. That app controls transmission and may keep cached frames or
recordings. Windows capture exclusion for the console is not guaranteed.

**Controls.** Freeze holds the last presented frame. Blank replaces it with
black. Their global shortcuts are active only while output is open. The
console preview can continue even with output closed, blank or frozen.
Close Stage to stop capture. Remove regions or delete layouts in Stage.
To clear all layouts, reset the Store app in Windows settings if available,
or close a portable installation and remove `%LOCALAPPDATA%\Stage\layouts.json`
and any `layouts.json.pending` left after an interruption.

[Support and privacy questions](README.md#support)
