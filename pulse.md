# Rusty Pulse privacy policy

Own Apps | Effective December 28, 2026

Pulse reads Windows performance counters, hardware and power readings, network
adapter details and addresses, process names and paths, signed-in user names,
services and startup entries. These can identify you or the software you use.
Pulse uses them to show activity and help diagnose slowdowns. It does not
inspect network traffic contents.

**Storage.** Pulse keeps performance samples, the names of resource-intensive
processes and per-app usage totals in your Windows profile, along with a theme
preference and a session lock. History covers about 24 hours; older records
may remain on disk until the next cleanup at startup or while Pulse runs.
Windows account permissions protect these files. Pulse does not separately
encrypt them.

**Sharing.** Pulse does not send these readings to Own Apps, sell them or
share them with advertisers. When you copy a path or identifier, it goes to
the Windows clipboard. Other apps and Windows clipboard history or sync may
access it, depending on your settings.

**Controls.** Use History and App history to review stored activity. Close all
Pulse windows to stop monitoring. To erase app data, reset Rusty Pulse in
Windows app settings if available. For a portable installation, close Pulse
and remove its `%LOCALAPPDATA%\Pulse` folder.

[Support and privacy questions](README.md#support)
