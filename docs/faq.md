# Onigio FAQ

### What is Onigio?

Onigio is an AI agent workspace by onigio.com. You install the desktop app on Windows or Linux, chat with the agent, and it does the work on your computer: editing files, running commands and, with [computer use](computer-use.md), operating apps on your screen. The same account also works on the web and in your phone's browser.

### Is Onigio free?

The desktop app is free to download from [onigio.com/download](https://onigio.com/download). Model usage is counted in credits; accounts include an allowance, and **Settings → Usage** shows roughly what each model costs per request. You can also connect your own model provider.

### Which systems does it run on?

Windows 10 and 11 (x64 and ARM64) and Linux `.deb` packages for Ubuntu 24.04 / Debian 13 or newer (x64 and ARM64). There is no macOS app yet; use the web version at [onigio.com/ask](https://onigio.com/ask).

### Can an AI agent control my Windows computer safely?

Onigio's computer use is built around you staying in charge: you pick which apps it may use and at what level, apps you did not pick are hidden and painted over in its screenshots, the screen edge glows while it holds your computer, `Esc` stops it at once, and it lets go after 2 minutes of doing nothing. Details in [computer use](computer-use.md).

### Where do the agent's commands run?

On Windows, inside a Linux (Ubuntu) virtual machine by default; the VM is the boundary and your drives are mounted inside it. On Linux, on your machine, in the folders you allow. In the web workspace, in a cloud sandbox.

### Can I use it from my phone?

Yes. Turn on [remote control](remote-control.md) on your computer, scan the QR code, and send tasks and approvals from your phone's browser. The agent keeps working on your computer.

### Can I talk to it instead of typing?

Yes. Start **Voice conversation** in Ask or **Voice mode** in the agent workspace. It keeps listening, reads its answers aloud, and you can interrupt it. Say something like "that's all, bye" to hang up. See [voice conversation](voice.md).

### How do I add tools to the agent?

Install MCP servers and Skills from the [Onigio store](https://onigio.com/store) with one command, for example `onigio install store:mcp/<name>`. See [MCP servers and Skills](mcp-and-skills.md).

### Does Onigio upload my files?

The agent reads files on your computer to do the task you gave it, and sends what it needs to the model you use. Keys used by installed MCP servers stay on your computer. You can hide earlier sessions or clear local history in **Settings → Privacy**.

### Is Onigio open source?

No. This repository holds Onigio's public documentation, changelog and issue tracker under CC BY 4.0; the application code is not published.

### How do I update?

**Help → Check for Updates** in the app, or install the newest build from [onigio.com/download](https://onigio.com/download) over the old one.

### Where do I report a bug?

[Open an issue](https://github.com/stareing/onigio/issues/new/choose) in this repository. For security problems see [SECURITY.md](../SECURITY.md).

### What does the name mean?

It comes from the Japanese *onigiri*, rice ball. Onigio was formerly called TastyRiceLog (tastyrice.org).
