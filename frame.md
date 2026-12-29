# Rusty Frame privacy policy

Own Apps | Effective December 29, 2026

Frame reads the videos and folders you select, including subfolders if
enabled. It uses Windows Media Foundation and installed Windows OCR to
sample frames, recognize on-screen text and identify chapter changes. It
does not transcribe audio or continuously watch folders. Brief or unclear
text may be missed or misread.

**Storage.** The local, unencrypted `library.redb` index contains video
paths, sizes, modification times, durations, sampling settings, language,
timestamps, recognized text and small JPEG chapter previews. These may
reveal sensitive content even after a video is moved or deleted. The index,
appearance preferences and session lock rely on Windows account permissions.

**Sharing.** Frame does not send videos, previews or text to Own Apps or
advertisers. Show file passes a path to Explorer. Copied paths, text or
timestamps may reach other apps, Windows clipboard history or sync. Saved
slides contain full-resolution frames. Shared or synced folders can make
them available elsewhere.

**Controls.** Review imports before confirming. Cancelling keeps completed
index entries or exports. Use Library > Remove to delete a video's entries.
To clear the entire index, reset the Store app in Windows settings if
available, or close a portable installation and delete
`%LOCALAPPDATA%\Frame\library.redb`. Removal is not secure erasure and
does not delete source videos, clipboard copies or exported PNGs.

[Support and privacy questions](README.md#support)
