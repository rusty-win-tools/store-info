# Rusty Tomorrow privacy policy

Own Apps | Effective December 29, 2026

Tomorrow checks Windows for changes that trigger your reminders. For armed
rules and the source you inspect, it reads present device names and instance
IDs, folder paths exposed by File Explorer, or connected network profile
names and IDs. These can identify your equipment, projects or workplace.
Tomorrow does not scan file contents or test Internet access. Brief changes
can be missed, and a matching network name does not establish trust.

**Storage.** Live lists stay in memory. Reminder messages, selected targets,
last event times, alert state and snoozes persist in plaintext in
`reminders.json` in your Windows profile. Saves use a temporary file in the
same folder. Appearance preferences and a session lock are also local and
rely on Windows account permissions.

**Sharing.** Tomorrow does not send reminders or activity to Own Apps or
advertisers. An alert can restore the app and reveal a message on screen.
Identifiers and paths you copy may be read by other apps, Windows clipboard
history or sync.

**Controls.** Dismiss pauses a rule; delete it to remove it. Closing stops
monitoring, but minimizing does not. Optional Start at sign-in adds a launch
command to your user registry. Turn it off in Settings before removing the
app. To clear local data, reset the Store app in Windows settings if available
or close a portable installation and remove `%LOCALAPPDATA%\Tomorrow`.

[Support and privacy questions](README.md#support)
