# Rusty Atlas privacy policy

Own Apps | Effective December 29, 2026

Atlas catalogs selected folders on local Windows volumes. It reads file
paths, sizes and modification times so you can search even when a drive is
disconnected. Optional fingerprint scans read file contents to compare
copies. Atlas checks volume identifiers, serials, labels and mount points to
recognize returning drives. A partial or outdated catalog cannot prove that
a file is unique or backed up.

**Storage.** The unencrypted `atlas.redb` database in your Windows profile
holds the catalog, scan and last-seen times, optional fingerprints and
retrieval requests, destinations and outcomes. It uses a memory cache, not
a file-content archive. Appearance settings and a session lock are also
local. Your Windows account and folder permissions govern access.

**Retrieval and sharing.** Confirmed requests survive restart. While Atlas
runs, it can automatically read, copy and verify the file when both volumes
are available. A synced destination may copy it elsewhere. Atlas does not
send the catalog or files to Own Apps or advertisers. Show in Explorer gives
Windows a path. Copied paths may reach other apps, clipboard history or sync.

**Controls.** Rescan replaces a snapshot. Forget removes it but does not
cancel retrievals. Use Remove in Retrievals to cancel a request or clear
its history. Delete completed copies and leftover `.atlas-*.part` files
separately. Reset the Store app in Windows settings if available, or close
a portable installation and remove `%LOCALAPPDATA%\Atlas\atlas.redb` to
clear the catalog and requests.

[Support and privacy questions](README.md#support)
