# Plopp

The free Mac app for the HTML apps your AI agent builds. Website: [plopp.app](https://plopp.app)

> **Status: in development.** There is no public release yet. Watch this repository to see when the first release is out.

AI coding agents make good small web apps. These apps stop being useful at the same point every time: they cannot keep data, cannot use files, and cannot be reached from a second machine. Plopp is the home for these apps.

## What Plopp does

- **Storage that lasts.** `localStorage` works with no code change. Plopp keeps the data in a database file per app.
- **Access to your files.** Each app has its own file area and can ask for one more folder. You decide, and you can remove the access later.
- **A tab of its own.** Apps open in tabs. Each app runs on its own origin in a sandbox, so one app cannot read another app's data.
- **Your other Macs.** Open the apps of one Mac from another Mac over your own Tailscale network.
- **Local first.** Apps and data are folders on your Mac (`~/Plopp`). No account, no cloud.

An app is a `.plppx` bundle: a folder with an `index.html` and an optional `plopp.json` manifest.

## Made for agents

- `plopp` command: makes, checks, tests and adds apps (`new`, `validate`, `dev`, `add`).
- Plopp skill for agents that read Agent Skills (Claude Code, Codex, Gemini CLI, Cursor).
- An MCP server and plugins for Claude Code and Codex come later.

## Requirements (first release)

macOS 14 or later, Apple silicon and Intel.

## Contact

- Bugs and ideas: [issues](https://github.com/PloppHQ/plopp/issues)
- Questions: [discussions](https://github.com/PloppHQ/plopp/discussions) or hello@plopp.app
- Security problems: [report in private](https://github.com/PloppHQ/plopp/security/advisories/new), not in a public issue

## Licence

Plopp is free to use, for private and for work use. It is not open source; this repository has no source code. The licence comes with the app. A [Digitalheld](https://digitalheld.ai) product.
