# Rusty Gesture privacy policy

Own Apps | Microsoft Store edition | Effective December 29, 2026

Rusty Gesture processes strokes drawn on the practice pad. It starts with
desktop listening off. If you start preview or shortcuts, a Windows mouse
listener checks the configured button and modifier state and collects
movement during the held gesture. It checks the foreground window and app
name to match a binding. There is no keyboard hook or screen capture.

Live attempts are processed in memory. Gesture shows the latest result, not
an activity history. Saved names, app bindings, actions, normalized training
shapes and activation preferences stay in bindings.json in Gesture's local
app data folder, alongside appearance and session files. Delete a binding in
Gestures to remove its saved examples.

Gesture does not send strokes to Own Apps. Only a separately confirmed
shortcut session can send a fixed Find or Zoom key combination to another
app. Minimizing leaves the listener active. Pause, Stop or close Gesture to
end listening.

[Support and privacy questions](README.md#support)
