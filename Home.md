English | [한국어](홈)

# cozzle

**The ADE for web developers**

Your terminal, browser and Git are in one window. Your agent uses the same browser you see, even on sites you're signed in to, and it never sees your passwords.

ADE stands for Agentic Development Environment. Start Claude Code or Codex in a cozzle terminal, and the agent drives the same screen through the `cozzle` command. It writes the code and checks the page in the browser tab you see. If something's off, it fixes it. cozzle also has a Git graph and a file editor.

- cozzle is a native app built in Rust with [gpui](https://www.gpui.rs/). Everything runs locally.[^readme]
- The interface is available in eight languages; this wiki uses the English labels. Change the language in [Settings](Settings#general) → General → **Language**.
- The [README](https://github.com/teamBuzzle/cozzle#readme) has an overview in English, 한국어, 日本語, 简体中文, Español, Français, Deutsch and Português (Brasil).

## Install

Run this in a terminal (recommended). It installs the latest release in `/Applications` and macOS opens it without a warning:

```sh
curl -fsSL https://raw.githubusercontent.com/teamBuzzle/cozzle/main/scripts/install.sh | sh
```

Or use the dmg:

1. Download `cozzle-v<version>-macos-universal.dmg` (for example `cozzle-v0.29.0-macos-universal.dmg`) from [Releases](https://github.com/teamBuzzle/cozzle/releases/latest).
2. Open the dmg and drag cozzle to the Applications folder.
3. Open cozzle once. macOS blocks it, because the app is not signed with an Apple Developer ID.
4. Go to System Settings → Privacy & Security and click **Open Anyway**, or run `xattr -dr com.apple.quarantine /Applications/cozzle.app`.

To build cozzle from source or run it for the first time, see [Getting started](Getting-Started).

## The window

| Area | What it holds |
|---|---|
| Left sidebar | Workspaces (folders), their tabs, and the subagents of each tab. **New tab** and **New workspace** buttons |
| Center | The tab bar and the current tab. You can split it into panes to show several tabs at once |
| Right panel | Four icons: Files, Source Control, Search, Agent. **⋯** opens Problems and Debug. The bell button opens notifications and the gear button opens settings |
| Status bar | Model, remaining plan limits and remaining context of Claude Code or Codex running in a cozzle terminal. On the right, the working folder of the current tab |
| Menu bar (macOS) | cozzle, File, Edit, View, Go, Window and Help menus[^menubar] |

Drag the edge of a sidebar to resize it. Press `⌘B` or `⌥⌘B` to hide it.

## Contents

**Start**
- [Getting started](Getting-Started): install, build, run, session restore

**Screen**
- [Workspaces and tabs](Workspaces-and-Tabs): tab types, split view, sidebar size
- [Right panel](Side-Panels): Files, Source Control, Search, Agent, Notifications
- [Terminal](Terminal): keys, find, terminal settings
- [Browser](Browser): address bar, staying signed in, extensions, developer tools
- [Git graph](Git-Graph)
- [Pull requests and issues (GitHub, GitLab, Gitea)](GitHub)
- [File editor](File-Editor)

**Agents**
- [AI agents](AI-Agents): Claude Code and Codex integration, subagents, permissions
- [Agents in containers](Agent-Containers): run an agent in docker or podman that sees only the workspace
- [cozzle CLI](Cozzle-CLI): `cozzle` command reference

**Reference**
- [Keyboard shortcuts](Keyboard-Shortcuts)
- [Settings](Settings)
- [Security and privacy](Security-and-Privacy)
- [Reliability and supply chain](Reliability-and-Supply-Chain): CI, dependency and release checks
- [Enterprise and security review](Enterprise-and-Security-Review): one page for a company security questionnaire
- [For organizations](For-Organizations): managed policy, audit log, proxy
- [Platform support](Platform-Support)
- [FAQ and troubleshooting](FAQ)
- [Feedback and issues](Feedback-and-Issues)
- [Releases and versioning](Releases-and-Versioning): for team members

[^readme]: [README.md](https://github.com/teamBuzzle/cozzle/blob/main/README.md)
[^menubar]: [src/menubar.rs](https://github.com/teamBuzzle/cozzle/blob/main/src/menubar.rs)
