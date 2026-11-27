# Computer use in Onigio

Computer use lets the Onigio agent operate apps on your Windows screen the way a person does: it takes a screenshot, moves the mouse, clicks and types. We use it to fill in Excel sheets, write PowerPoint titles and draw in Paint.

![Side by side layout: Paint on the left being operated, the conversation with each step on the right](../assets/computer-use-side-by-side.jpg)

Available in the Windows desktop app. (Linux X11 support exists in the code but is less tested.)

## Asking for it

Say what you want and which app to use, for example:

> Open the November store sales sheet in Edge, put the totals in Excel with a formula, save it as `D:\out\sales.xlsx`, and write the total into the PowerPoint title. Work in these apps; don't use the command line.

What helps:

1. Where the data is.
2. What result you want.
3. Where to save it.
4. What it must not do. Adding "if you can't do it, stop and tell me" also helps.

It writes its progress and replies in the language you use, and finds apps by their English or program name on a localized system (Paint for 画图, for example).

## How you stay in control

**You grant apps, not the whole screen.** At the start you tick the apps the agent may use, each at a level: view only, click, or full control. The grant lives in memory only. It expires after 30 minutes without any computer use, or 24 hours after you approved it, whichever comes first.

**Apps you did not grant are hidden from it.** Before each screenshot, apps outside the grant are minimized, and anything still visible from them is painted over in the screenshot. If Onigio cannot work out which areas to cover, it does not send the screenshot at all.

**You can see when it is working.** While the agent holds your computer, the edge of the screen glows. The glow follows who holds the computer, not each single click.

**`Esc` stops it.** Press `Esc` at any time. Onigio listens only for a key pressed by a person; keystrokes the agent itself sends cannot trigger or swallow it. The agent is told that you stopped it, and asks how to continue.

**It lets go on its own.** If the agent holds the computer for 2 minutes without doing anything, it releases it.

**It refuses what it cannot do safely.**

- A window running as administrator in front: it says so and asks you to move it, because Windows would silently drop its input.
- Lock screen, UAC prompts and Ctrl+Alt+Del: it waits (up to 60 seconds by default, `Esc` still works), wakes a sleeping screen when it can, and asks you to unlock a locked one instead of clicking on a black screen.
- File dialogs are checked before it types a path, so *Save As* does not save before the file name is in.

## Window layouts

- **Leave in place**: windows stay where they are.
- **Side by side**: the app in use on one side, the Onigio conversation on the other (screenshot above).
- **Full screen**: the window in use is maximized; the taskbar stays.

Side by side and full screen move only the window in use; the app's other windows stay put and its dialogs open in the same pane. The previous layout is restored afterwards, also after a crash.

## When something goes wrong

Steps that depend on each other run as one batch and stop at the first failure. If a result is not what was expected, the agent checks each step to find the one that went wrong instead of repeating the same steps. A timeout is reported as a timeout, never as "you denied it".

## Limits we know about

- Your own mouse and keyboard input during a run is not detected yet.
- When a session is started from another device, the approval card is answered on this computer.
- macOS is not supported.

## Further reading

Engineering articles about agents and MCP are on the [Onigio blog](https://onigio.com/blog). Questions about computer use: [open an issue](https://github.com/stareing/onigio/issues/new/choose).
