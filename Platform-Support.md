English | [한국어](지원-플랫폼)

This page is for anyone choosing or running cozzle on Linux or Windows, or setting it up for a team on all three. Linux and Windows are first-class: ✓ means the feature works there, the same way or through that system's own equivalent, and each gap has a one-line reason.

cozzle is built and tested on macOS, Linux (x86_64) and Windows (x86_64) on every push to `main`, on every pull request and once a week.[^ci] It is used daily on macOS.

## Support by system

| Feature | macOS | Linux | Windows | How, or why not |
|---|---|---|---|---|
| Terminals, agents, Git, files, editor, search, browser tab, agent browser commands | ✓ | ✓ | ✓ | |
| Managed policy and audit log | ✓ | ✓ | ✓ | Configuration profile, `/etc/cozzle/policy.json` (root-owned), `HKLM\Software\Policies\Buzzle\cozzle` |
| **Update Now** (signed checksum and version check) | ✓ | ✓ | ✓ | Replaces the app, or both binaries; winget installs update through winget.[^install] A folder cozzle cannot write to opens the download instead |
| Saved logins | ✓ | ✓ | ✓ | Keychain on macOS; an encrypted vault elsewhere, because those password stores let any program you run read them. See [Security and privacy](Security-and-Privacy#saved-logins-on-linux-and-windows)[^vault] |
| Prevent sleep while agents work | ✓ | ✓ | ✓ | `caffeinate`, `systemd-inhibit`, `SetThreadExecutionState` |
| Delete to the Trash | ✓ | ✓ | ✓ | Trash, `gio trash`, Recycle Bin |
| Notifications | ✓ | ✓ | ✓ | Notification center, `notify-send`, a system toast |
| Notification click-through and Allow/Deny buttons | ✓ | ✓ | ✗ | Linux uses notification actions. A Windows toast can only call back into an app registered with a COM activator, which a portable zip cannot register |
| Notification sound switch | ✓ | — | — | Not needed: the system's own notification settings decide the sound there |
| Permissions page (camera, microphone, disk) | ✓ | — | — | Not needed: only macOS asks per app |
| Terminals survive an app restart | ✓ | ✓ | ✗ | The terminal host needs Unix sockets and passing terminals between processes |
| Request card before agents use saved logins | ✓ | ✗ | ✗ | The card is drawn by the page dialog code below; until then agents are refused while the setting is on, which is the safe answer |
| Page dialog cards (`alert`, `confirm`, `prompt`, `browser dialog`) | ✓ | ✗ | ✗ | They hook WKWebView's UI delegate; the other web views show their own dialogs and the web view library does not let cozzle answer them |
| Save-password bar | ✓ | ✗ | ✗ | It reads the typed password in the separate script world; elsewhere that would mean the page world, which page scripts and agent `eval` share |
| Design Mode | ✓ | ✗ | ✗ | It runs in a separate script world, which the other web views do not offer; in the page world a page could forge its edits |
| `browser screenshot` | ✓ | ✗ | ✗ | It uses WKWebView's snapshot call, which the web view library does not offer for the others |
| Browser extensions | ✓ (15.4+) | ✗ | ✗ | They use WKWebExtension |
| Passkeys | ✗ (Developer ID builds only) | engine | engine | macOS needs an entitlement Apple grants only with a Developer ID, which the current releases do not have; elsewhere the web view's own support applies |
| Menu bar, About, Dock icon | ✓ | — | — | macOS concepts; the same commands are in the command palette and shortcuts |
| Language order from the system | ✓ | ✓ | ✓ | System list, `LANG` |
| Browser safe rendering | — | ✓ | — | A WebKitGTK workaround. See [Browser](Browser#linux-rendering) |

✓ works, ✗ missing, — not needed on that system.

## Requirements

- Linux: glibc 2.39 or later and WebKitGTK 4.1. The app links WebKitGTK and does not start without it; the install script checks for it first. See [Getting started](Getting-Started).
- Agent integration needs zsh, bash or sh.

[^ci]: [.github/workflows/ci.yml](https://github.com/teamBuzzle/cozzle/blob/main/.github/workflows/ci.yml)
[^install]: [src/update/install.rs](https://github.com/teamBuzzle/cozzle/blob/main/src/update/install.rs)
[^vault]: [src/login_vault.rs](https://github.com/teamBuzzle/cozzle/blob/main/src/login_vault.rs)
