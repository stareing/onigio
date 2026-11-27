# MCP servers and Skills for the Onigio agent

The Onigio agent can use extra tools through [MCP](https://modelcontextprotocol.io) servers and reusable Skill packs. The Onigio store lists ones you can install with one command.

## Install from the store

Open an MCP server or Skill page in the [Onigio store](https://onigio.com/store), copy its **Install with Onigio Agent** command and run it in a terminal on your computer:

```sh
onigio install store:mcp/<name>     # an MCP server
onigio install store:skill/<name>   # a Skill
onigio search <keywords>            # find installable tools
```

Keys an MCP server needs stay on your computer; they are not uploaded to onigio.com.

Browse:

- [MCP servers](https://onigio.com/store/mcp)
- [Skills](https://onigio.com/store/skills)
- [Open-source tool radar](https://onigio.com/apps/tools): MCP servers, Skills and CLI tools collected from the official MCP registry and GitHub

## Skills

A Skill is a folder with a `SKILL.md` that tells the agent when and how to do a task, optionally with scripts and reference files. Onigio installs Skills under `~/.onigio/skills`; a project can also carry its own in `.onigio/` (a project that only has `.codex/` is read too).

## Project folder

Per-project settings live in `.onigio/` in the project, and the agent's home is `~/.onigio` (override with `ONIGIO_HOME`).
