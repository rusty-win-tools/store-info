# Rusty Fork privacy policy

Own Apps | Effective December 29, 2026

Fork reads selected local folders, including hidden files, to make an
independent copy, compare changes and preview differences. It reads file
contents for copying and fingerprinting. It uses your Windows permissions
and can watch for changes while a project is open. Merging requires review
and confirmation and can change or remove files on the chosen side.

**Storage and recovery.** Unencrypted project records contain folder paths
and identities, names, types, sizes, fingerprints and backup locations, not
historic file contents. They stay in your Windows profile with appearance
settings and a session lock. Discard changes the `.fork` record to
`.retired` and renames the working folder. It does not erase either.

Working copies and `Rusty Fork backup` folders contain real files. A backup
beside the destination can include earlier versions, staged incoming files
and a review plan. An interruption can leave a partial merge or a
`Rusty Fork pending` folder. Backups do not expire automatically.

**Sharing and controls.** Fork does not upload data to Own Apps or
advertisers. Synced folders may copy changes elsewhere. Copied paths, text
or errors can reach other apps, clipboard history or sync. The optional
Explorer command stores the executable path in your user registry and
passes your selected folder to Fork. Remove it on the Explorer page.

Check recovery folders before deleting unwanted copies or backups yourself.
To clear records, reset the Store app in Windows settings if available, or
close a portable installation and remove `%LOCALAPPDATA%\Fork`. This does
not undo merges or remove the folders above.

[Support and privacy questions](README.md#support)
