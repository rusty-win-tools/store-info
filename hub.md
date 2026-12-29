# Rusty Hub privacy policy

Own Apps | Effective December 29, 2026

Hub checks managed apps and executables you import for product name, version
and compatibility with your PC. With your Windows permissions it can install,
replace, launch or remove its own portable copies. It does not manage Store
installations. Import only files you trust. Local version checks do not
authenticate the publisher.

**GitHub.** Release checks and downloads run only on request through GitHub
CLI. They require an existing sign-in with release access. GitHub receives
authenticated requests identifying the apps and, for downloads, the version
and processor-specific file, along with connection information. GitHub
handles these requests and visits to its pages under its own privacy policy.
Hub does not save GitHub tokens. You can import a local EXE offline instead.

**Storage.** Hub saves pins and shortcut assignments in `library.json`
alongside appearance preferences and a session lock in your Windows profile.
It can also write appearance settings for compatible apps. Managed copies
and temporary installation folders use `%LOCALAPPDATA%\Rusty\apps`.
Interrupted installs can leave `install-` folders there.

**Handoff and controls.** File paths stay in memory until cleared or exit.
Hub passes them to the app you choose, not to GitHub, Own Apps or advertisers.
Sending in Relay is a separate step. Clearing Handoff does not delete files.
Unpin apps or change shortcuts in Hub. Closing releases global shortcuts.
Remove deletes the managed executable and shortcut, not imported originals
or the other app's data. Manage GitHub sign-in separately in GitHub CLI.

[Support and privacy questions](README.md#support)
