# Onigio desktop app

The desktop app puts the Onigio agent workspace on your own computer. The agent reads and writes only the folders you allow, sits in the system tray, and can be handed to your phone with remote control.

## Install

1. Download the build for your system from [onigio.com/download](https://onigio.com/download). The page shows the version, release date and SHA-256 checksum of each build.
2. Windows: run the `.exe` installer. Linux: `sudo apt install ./Onigio_<version>_<arch>.deb`.
3. Start Onigio and sign in.

Supported systems: Windows 10 and 11 (x64 and ARM64), Linux `.deb` for Ubuntu 24.04 / Debian 13 or newer (x64 and ARM64). There is no macOS build yet.

## Sign in

Onigio uses your onigio.com account everywhere: desktop app, website and phone browser.

- **Sign in with browser** opens onigio.com; after you click *Allow* the app comes back to the front and the chat window is signed in to the same account.
- **Settings → Account** shows whether this computer, the web and the cloud are signed in, and fixes what is missing with one click.
- From a terminal: `onigio login` (see [CLI](cli.md)).

## Sessions

- Each session works in a folder. New sessions can write to their work folder by default; a project you have not trusted gets no extra permissions.
- Commands and file edits ask for approval. Choose **Allow for this session** and the same session will not ask again for ordinary commands and edits.
- **Rewind** a conversation to an earlier message. The rewind takes effect when you send the next message and can be undone until then.
- **Summarize up to here** turns the messages before the one you pick into a summary and keeps the rest.
- Search sessions by content and by folder.
- **Settings → Privacy** can hide earlier sessions (only sessions started afterwards are listed) and clear local history after saving a backup.
- **Settings → Usage** shows roughly how many credits each model takes per request, and your heaviest sessions.

## Linux virtual machine

On Windows the agent runs inside an Ubuntu virtual machine by default.

- Inside the VM the agent has full access. The VM is the boundary, not a permission prompt.
- Your fixed drives are mounted in the VM under `/mnt/<drive letter>`, accessed as your Windows user.
- Running `cmd.exe` or a Windows `.exe` path from the VM runs it on your computer.
- The VM image is downloaded the first time it is needed. The VM keeps running with the app, gives memory back when idle and uses your computer's time zone.
- Sessions remember where they last ran (this computer or the VM) and reopen there.

## Notifications

When you are away, finished tasks, approvals and [computer use](computer-use.md) steps that need you are sent to your phone or browser.

## Troubleshooting

- **Help → Troubleshooting → Check network** measures the proxy route and the direct route and suggests what to change.
- **Help → Check for Updates**, or install the newest build from [onigio.com/download](https://onigio.com/download) over the old one.
- Still stuck? [Open an issue](https://github.com/stareing/onigio/issues/new/choose).
