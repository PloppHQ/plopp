# Plopp

Plopp is a Mac app for the small web apps that AI agents make. An agent (or you) adds an app to Plopp. Plopp keeps the app's data on your Mac, lets the app use files in folders you choose, shows your apps in a library, opens them in tabs, and lets your other Macs use them over [Tailscale](https://tailscale.com).

Plopp is free. It runs on macOS 14 or later, on Apple silicon and Intel Macs. Website and docs: [plopp.app](https://plopp.app).

**This repository has the downloads, the issues and the discussions of the app, not its source code.** The other public parts:

| Repository | What is in it |
|---|---|
| [PloppHQ/cli](https://github.com/PloppHQ/cli) | the command line tool `plopp`, the app format with its JSON Schema, and `plopp-kit`: the code that stores the data of an app, serves it and keeps apps apart. The source is public so that you can read and check it |
| [PloppHQ/skills](https://github.com/PloppHQ/skills) | the agent skill |
| [PloppHQ/homebrew-tap](https://github.com/PloppHQ/homebrew-tap) | the Homebrew formula of the tool |

> **Status:** public preview (0.9.x), to try Plopp before version 1.0.0. It can still have bugs. Until 1.0.0, get the command line tool with Homebrew or use the copy in the app: `curl -fsSL https://plopp.app/install | sh` works from 1.0.0 on.

## What an app is

A Plopp app is a folder with the extension `.plppx` (macOS shows it as one file). It holds an `index.html`, the other web files of the app, and an optional manifest `plopp.json`:

```
Habits.plppx/
  index.html      the start page (required)
  plopp.json      id, name, description, version, icon, folders (optional)
  app.js, *.css   any other files
```

- **Data:** the app uses `localStorage` as in a browser. Plopp stores it on your Mac, so it stays after a restart and when the bundle is replaced by a new version.
- **Files:** `window.plopp.files` reads and writes files in the app's own area, and in folders that you grant with `plopp.files.pick()`.
- **Manifest:** [`manifest.v1.json`](https://github.com/PloppHQ/cli/blob/main/schema/manifest.v1.json) is the JSON Schema of `plopp.json`. Put `"$schema": "https://plopp.app/schema/manifest.v1.json"` in a manifest and your editor checks it.

Plopp never writes into a bundle. A single HTML file, or a folder or zip of web files, can be imported: Plopp then makes a new bundle from a copy.

## Install

- **The app:** download [Plopp.dmg](https://plopp.app/download/mac/), open it, and drag Plopp to Applications. Plopp updates itself.
- **The command line tool `plopp`:** `curl -fsSL https://plopp.app/install | sh`, or `brew install plopphq/tap/plopp`. The app also has it inside: `/Applications/Plopp.app/Contents/MacOS/plopp`.
- **The agent skill:** `npx skills add plopphq/skills` installs the skill `plopp` for Claude Code, Codex, Gemini CLI, Cursor, Copilot, OpenCode and other agents ([skills CLI](https://github.com/vercel-labs/skills)).

## Make your first app

### With an agent

Install the skill, then ask your agent for a small app, for example: "Make a habit tracker for Plopp." The skill teaches the agent the bundle, the manifest, the SDK and this loop: `plopp new`, build, `plopp validate`, `plopp add`, `plopp open`. The app then opens in a new tab in Plopp.

### With the command line tool

```sh
plopp new Habits              # makes Habits.plppx in this folder (template: blank)
# edit Habits.plppx/index.html
plopp validate Habits.plppx   # structure, plopp.json, size, links, SDK use
plopp dev Habits.plppx        # optional: test in a browser, with a working SDK
plopp add Habits.plppx        # adds it to Plopp (starts Plopp if it does not run)
plopp open Habits             # opens it in a tab
```

To update an app, run `plopp add --replace Habits.plppx`. The app's data is kept. Every command takes `--json` for scripts.

### Without tools

Double-click a `.plppx` in Finder, drag it into Plopp's window, or use File → Add App…. A single HTML file, or a folder or zip of web files, opens the import wizard.

## Use your apps on your other Macs

Plopp shares over Tailscale only. Sharing is off by default.

1. On the Mac that has the apps (the host): Settings → Sharing → turn on "Share this Mac's apps". Copy the access token and the address (for example `100.101.42.7:4747`).
2. On the other Mac: click Add Host… in the sidebar, then type a name, the address and the token.

The host's apps then show in the library of the other Mac. The data stays on the host: the other Mac reads and writes it through the host. Folders work when they are granted on the host. New Token… on the host stops the old token at once; the other Macs then need Change Token….

## Security model

This section tells what Plopp protects you from and what it does not. Read it before you share.

**What Plopp protects:**

- **Apps are kept apart.** Each open app has its own origin `http://127.0.0.1:<port>`, in a sandboxed frame. An app cannot read the pages, data or token of another app, and cannot reach Plopp's own interface or its internal commands. This is the same for apps from other Macs.
- **Files only where you allow it.** An app gets its own file area. Other folders only after you choose them in a dialog that names the app and its reason. Paths that go outside a granted folder (`..`, symbolic links) are refused.
- **Sharing needs the token.** The sharing server is off by default. When on, it listens only on the Tailscale address of the Mac (or on `127.0.0.1` with "This Mac only"), and every request needs the access token: 32 random bytes, compared in constant time, sent only in the `Authorization` header. Without the token, a request gets `401` before its body is read. New Token… also closes the connections that were open with the old token. Connection and size limits keep a peer from freezing Plopp.
- **Tokens are in the Keychain.** This Mac's token and the tokens of other hosts are in the login Keychain, not in files, logs or URLs. The token is copied to the clipboard marked as concealed, so clipboard managers do not keep it.
- **A host cannot attack the Mac that uses its apps.** The other Mac shows the host's apps in frames on its own `127.0.0.1` origins, never in Plopp's own interface. Text from the host is shown as plain text, and the size of everything it sends is limited.
- **The control socket is yours.** The command line tool talks to Plopp through a Unix socket that only your user can open (mode 0600, and Plopp checks that the other process runs as you).

**What Plopp does not protect (v1):**

- **Other programs and other users on the same Mac.** An app's pages on `127.0.0.1:<port>` are served without a token, and each page has the app's session token in it. A program on the same Mac that can open network connections to `127.0.0.1` (also a program of another macOS user, or a sandboxed app with network access) can find the port, read the token, and then read and change that app's data and granted files. For an app from another Mac, that also reaches the host's data for that app. Only run programs on your Mac that you trust, and do not share a Mac with people you do not trust. A stronger design is planned for a later version.
- **Networks other than Tailscale.** The sharing server speaks plain HTTP. Tailscale encrypts the traffic between your Macs; a local network does not, so Plopp has no "all networks" option. Anyone who has your token and can reach the address can use your shared apps: give it only to your own Macs.
- **The apps themselves.** Plopp does not check what an app's code does. Apps may load files from the internet (many use libraries from a CDN) and may send your data there. Add apps only from sources you trust, and read what an agent made before you give it a folder.

Found a security problem? See [SECURITY.md](SECURITY.md).

## Help, bugs and ideas

- Docs: [plopp.app/docs](https://plopp.app/docs/)
- Bugs: [issues](https://github.com/PloppHQ/plopp/issues). Questions and ideas: [discussions](https://github.com/PloppHQ/plopp/discussions) or hello@plopp.app
- Security problems: [report in private](https://github.com/PloppHQ/plopp/security/advisories/new), not in an issue
- Code: the tool, the SDK and the format are in [PloppHQ/cli](https://github.com/PloppHQ/cli), to read and check. Neither repository takes code changes from outside.

## Licence

Plopp is free to use, for private and commercial work: [LICENSE.txt](LICENSE.txt). The same licence is for its tools: the command line tool, `plopp-kit`, the skill and the app format. The licences of the third-party code in the app are in the app: Help → Licenses….

