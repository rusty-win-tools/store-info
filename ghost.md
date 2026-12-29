# Rusty Ghost privacy policy

Own Apps | Effective December 29, 2026

Ghost observes manual left clicks and registers global shortcuts only during
a recording or playback session you confirm. By default, the first eligible
click selects one process for recording. You can opt into recording across
foreground apps. Playback points to a target; you make the click.

**Access.** Ghost uses Windows process information and UI Automation to match
executable names, window classes, relative positions and available control
types, IDs and bounds. Short control labels are optional and off by default.
Ghost skips recognized password targets. It does not record the screen,
typing, clipboard, window titles or text field values. Control metadata can
still reveal private information, and a marker can point to the wrong item.

**Storage and sharing.** Drafts stay in memory. A saved `.ghost` file is
unencrypted JSON containing your title, prompts and click targets. Saving
uses a `.pending` file beside the destination. A shared or synced folder
may expose the guide to others. Ghost does not transmit guides to Own Apps,
advertisers or other users. Local appearance settings and a session lock
persist under Windows account permissions.

**Controls.** Stop with Ctrl+Shift+F10. Review every step before sharing.
Choose **Use point only** to remove control metadata from the draft, not
earlier saves. Delete unwanted guides and any interrupted saves separately.
Closing Ghost discards unsaved work, not copies others already have.

[Support and privacy questions](README.md#support)
