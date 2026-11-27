# Changelog

Release notes for the Onigio desktop app. Download the latest build from [onigio.com/download](https://onigio.com/download).

## 1.1.2 (2026-11-24)

- Added «Sign in with browser» now signs the chat window in to the same account, and the app comes back to the front after you click Allow; the sign-in page has this button too
- Added Settings › Account and the account menu show whether this computer, the web and the cloud are signed in, with a one-click fix for what is missing
- Added Help › Troubleshooting › Check network: measures the proxy and direct routes and suggests what to change
- Added Settings › Privacy: hide earlier sessions (only sessions started afterwards are listed), and clear local history after saving a backup
- Added when you are away, finished tasks, approvals and computer use needing you are sent to your phone or browser
- Added «Allow for this session» for ordinary commands and file edits, so the same session does not ask again
- Added search sessions by content and folder
- Improved Usage shows roughly how many credits each model takes per request and your heaviest sessions
- Improved signing out responds at once and no longer looks stuck on a slow network

## 1.1.1 (2026-11-23)

- Fixed signing in with your password in Settings not signing the chat page in to the same account
- Fixed the chat page jumping to the sign-in page after signing in with the browser from Settings, instead of offering to sign in to the same account
- Improved computer use writes its progress and replies in the language you use
- Improved computer use finds an app by its English or program name on a localized system (Paint for 画图, for example)
- Fixed computer use pressing the mouse button where the pointer already was instead of at the given position, so brush strokes started in the wrong place
- Fixed browser sign-in failing at the last step when a system proxy briefly dropped the connection
- Improved when a computer use result is not what was expected, it checks each step to find the one that went wrong instead of repeating the same steps

## 1.0.5 (2026-11-22)

- Improved signing in with your password in Settings now signs the chat page in to the same account, so you don't sign in twice
- Improved when this computer is signed in but the chat page isn't, a prompt in the bottom-left signs the page in to the same account in one click

## 1.0.4 (2026-11-22)

- Added three window layouts for computer use: leave in place, side by side, and full screen (the window in use is maximized, the taskbar stays)
- Added computer use can bring forward a window hidden behind another window of the same app
- Improved side by side and full screen move only the window in use; the app's other windows stay put, and its dialogs open in the same pane
- Improved computer use tells a locked screen from a screen saver, a display that is off, and sleep: it wakes the screen when it can and asks you to unlock when it is locked, instead of working on a black screen
- Improved each computer use step is faster, and steps that depend on each other run together and stop at the first failure
- Improved when a window running as administrator is in front, computer use says so and asks you to move it
- Fixed the first click or keystroke being refused right after other windows were hidden
- Fixed Save As saving before the file name was typed in

## 1.0.3 (2026-11-22)

- Added undo for rewinding a conversation: a rewind takes effect when you send the next message, and can be taken back until then
- Added "Summarize up to here": the messages before the one you pick become a summary, the rest stay as they are
- Added sessions remember where they last ran (this computer or the Linux virtual machine) and reopen there
- Added math, chemical formulas, playable sheet music, molecules, maps and 3D models in conversations
- Improved the Linux virtual machine stays running with the app, gives memory back, and keeps the computer's time zone
- Improved computer use: when you ask for it, the work happens in the app itself; when a hidden window holds the focus it says so and asks you; shorter waits after each action
- Improved new sessions can write to their work folder by default; a project you have not trusted gets no extra permissions
- Fixed garbled Chinese in command output on Windows
- Fixed requests still going online after switching to your own model
- Fixed the session list emptying and closed notices coming back when switching where a session runs
- Fixed "outside the allowed folders" when opening a scratch session from the earlier data folder
