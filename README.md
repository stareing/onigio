<p align="center">
  <a href="https://onigio.com"><img src="assets/logo-full.svg" alt="Onigio" height="64"></a>
</p>

<p align="center">
  <b>A desktop AI agent that works on your own computer.</b><br>
  Windows and Linux · computer use · Linux VM sandbox · MCP servers and Skills · remote control from your phone
</p>

<p align="center">
  <a href="https://onigio.com/download">Download</a> ·
  <a href="https://onigio.com">Website</a> ·
  <a href="docs/README.md">Docs</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="docs/faq.md">FAQ</a> ·
  <a href="README.zh-CN.md">中文</a>
</p>

![Onigio for desktop: give your AI a computer of its own](assets/onigio-desktop-poster.jpg)

## What Onigio is

Onigio is an AI agent you install on your computer. You chat with it, hand it a task, and it reads and writes files, runs commands and operates desktop apps to get the task done. It only touches the folders and apps you allow.

The same account works in three places:

- **Desktop app** (Windows 10/11 x64 and ARM64, Linux `.deb` x64 and ARM64). The agent runs on your machine. On Windows it runs inside a Linux virtual machine by default, so commands it runs stay inside the VM.
- **Web** at [onigio.com/ask](https://onigio.com/ask). Chat, search and an agent workspace whose agent runs in a cloud sandbox. Nothing to install.
- **Phone browser**. Turn on remote control on your computer, scan the QR code, and keep directing the agent on your computer from your phone.

The name comes from the Japanese *onigiri* (rice ball).

## What it can do

| Area | What you get |
| --- | --- |
| Coding and files | Reads, edits and creates files in your work folder, runs commands, shows every step as it happens. You approve commands and edits, or allow them for the rest of a session. |
| [Computer use](docs/computer-use.md) | Operates Windows apps on your screen: fills an Excel sheet, writes a PowerPoint title, draws in Paint. You choose which apps it may touch; the screen edge glows while it works; press `Esc` to take control back. |
| [Linux VM](docs/desktop-app.md#linux-virtual-machine) | On Windows the agent works inside an Ubuntu VM with full access to the VM, with your drives mounted. The VM is the boundary. |
| [Remote control](docs/remote-control.md) | Start a session on your computer from your phone. You get notified when a task finishes or needs your approval. |
| [MCP servers and Skills](docs/mcp-and-skills.md) | Install tools for the agent with one command, e.g. `onigio install store:mcp/<name>`. Keys stay on your computer. |
| [Command line](docs/cli.md) | The `onigio` CLI that powers the desktop app also works on its own in a terminal. |
| [Voice conversation](docs/voice.md) | Talk instead of typing: it keeps listening, answers out loud, and you can cut in at any time. Say "bye" to hang up. On-device speech models in the desktop app. |
| Rich answers | Math, chemical formulas, playable sheet music, molecules, maps and 3D models render in the conversation. |
| Your own model | Point the app at your own model provider instead of the built-in models. |

## Download

Get the installer from **[onigio.com/download](https://onigio.com/download)**. Every build on that page lists its SHA-256 checksum.

| Platform | Package |
| --- | --- |
| Windows 10/11, x64 | `.exe` installer |
| Windows 10/11, ARM64 | `.exe` installer |
| Linux x64 (Ubuntu 24.04, Debian 13 or newer) | `.deb` |
| Linux ARM64 (Ubuntu 24.04, Debian 13 or newer) | `.deb` |
| macOS | not yet; use the [web version](https://onigio.com/ask) |

To update, use **Help → Check for Updates** in the app, or install the latest build over the old one.

## Documentation

- [Desktop app](docs/desktop-app.md): install, sign in, sessions, permissions, the Linux VM
- [Computer use](docs/computer-use.md): how the agent operates apps on your screen, and how you stay in control
- [Remote control](docs/remote-control.md): drive the agent on your computer from your phone
- [Voice conversation](docs/voice.md): talk to the agent, interrupt it, dictate, on-device speech models
- [MCP servers and Skills](docs/mcp-and-skills.md): give the agent more tools
- [Command-line agent](docs/cli.md): `onigio login`, `onigio remote-control`, `onigio install`, `onigio search`
- [GitHub and Hugging Face trends](docs/trends.md): the open-source trend data on onigio.com
- [Open-source projects we build on](docs/acknowledgements.md)
- [FAQ](docs/faq.md)
- [Changelog](CHANGELOG.md)

Long-form engineering write-ups (MCP, RAG, agents, prompt caching) are on the [Onigio blog](https://onigio.com/blog).

## About this repository

This repository is the public home of Onigio: documentation, the changelog and the [issue tracker](https://github.com/stareing/onigio/issues). The application source code is not published here.

- Found a bug or want a feature? [Open an issue](https://github.com/stareing/onigio/issues/new/choose).
- Security problem? See [SECURITY.md](SECURITY.md) and please do not file it as a public issue.

## License

The documentation in this repository is licensed under [CC BY 4.0](LICENSE). The Onigio name, logo and mascots are not covered by that license.
