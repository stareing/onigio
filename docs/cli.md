# The `onigio` command-line agent

The same agent that powers the desktop app can be used directly from a terminal. It is installed with the desktop app.

| Command | What it does |
| --- | --- |
| `onigio login` | Sign this computer in with your onigio.com account (you confirm in the browser). |
| `onigio remote-control` | Turn on [remote control](remote-control.md); prints a session link and a QR code. |
| `onigio install store:mcp/<name>` | Install an MCP server from the store. Keys stay on this computer. |
| `onigio install store:skill/<name>` | Install a Skill from the store. |
| `onigio search <keywords>` | Search the store for installable tools. |

## Files and environment

- Home folder: `~/.onigio`, or the folder in `ONIGIO_HOME`.
- Project settings: `.onigio/` in the project folder.
- API credentials can be supplied with `ONIGIO_API_KEY`.

## Windows notes

On Windows the agent runs shell commands through Git Bash when it is installed. Inside the desktop app it normally runs in the [Linux virtual machine](desktop-app.md#linux-virtual-machine) instead.
