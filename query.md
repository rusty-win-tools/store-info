# Rusty Query privacy policy

Own Apps | Microsoft Store edition | Effective December 29, 2026

Query reads the local SQLite file you open, including its schema, row
values, file metadata and write-ahead log status. The open path, displayed
records and staged edits are held for the session. Query keeps no database
history or saved drafts. Its folder in your local Windows app data holds
only appearance preferences and a session lock. Close Query before removing
those files. Windows file dialogs may remember paths.

Undo or discard pending edits before writing. Confirmed changes persist in
the original database, and SQLite may create transaction journals. Closing
Query or clearing its settings does not reverse those changes. Keep a
separate backup and manage the database with its owning application.

Query does not upload records to Own Apps or contact a database service.
Copy original puts the chosen value on the Windows clipboard, where other
apps, clipboard history or sync may access it. Manage those copies
separately.

[Support and privacy questions](README.md#support)
