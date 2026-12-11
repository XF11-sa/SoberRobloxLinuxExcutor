# paw executor

A native Linux executor for **Roblox Sober (x86_64)**. Type plain Lua in the app, press **EXECUTE**, and the Roblox client's own Luau VM runs it in the joined game. Built in C++/Qt — no Python source is shipped.

![paw executor main window](screenshots/01-main-window.png)

## What it does

- Injects compiled Luau chunks into the **experience VM**, so typed Lua sees the real game (`game`, `Players.LocalPlayer`, `workspace`, `RunService`, etc.).
- Prints go to the in-game Developer Console and the app's output panel.
- **Sticky auto-attach**: press nothing — it detects the Sober client and attaches itself, even across game joins.
- Cosmetic 15-second `READY` countdown at the top when a client is detected.
- Tabbed editor, syntax highlighting, script open/save, clear output.
- Runs either plain Lua you type or pre-compiled `*.pawc` bytecode chunks from the scripts folder. No source is exposed in those files.

![attached and ready](screenshots/02-attached-ready.png)

## Install

Linux x86_64 only. You need:

```bash
sudo apt update
sudo apt install -y python3 flatpak
sudo apt install -y libqt6core6 libqt6gui6 libqt6widgets6
```

Install **Sober** (Roblox for Linux) as a flatpak and log in.

Download the latest build from [Releases](../../releases) and extract it to a path **without spaces**, e.g. `~/paw-executor/`. Spaces break the `ld.so.preload` path the agent uses.

## Run

Double-click `Paw Executor.desktop`, or run:

```
~/paw-executor/paw-executor
```

The app arms the preload automatically on launch. The first time (and after any Sober update), close Sober fully, keep the executor open, then open Sober again — the app attaches on its own and shows `READY`.

The app uses your system's normal sudo permission to place a compiled script inside Sober's sandbox.

## Scripts

Your compiled scripts go in **`Ur lua scripts (here)/`**. Click **open .lua**, pick a `*.pawc`, then **EXECUTE**. You can also type plain Lua directly in the editor and press **EXECUTE** (or `Ctrl+Return`).

## Folder layout

- `paw-executor` — application binary
- `Paw Executor.desktop`, `paw-icon.png` — desktop launcher
- `libs-scripts to run it/` — in-client agent, host CLI, opcode map, compiled helpers, dependency notes
- `Ur lua scripts (here)/` — compiled scripts
- `HOW TO USE.md` — full user guide

## Releases

Published builds are on the [Releases page](../../releases). Each release contains a zip of the complete public folder — download, extract, run.

## Note

For use with your own Roblox account in games you are authorized to test. Roblox client updates change the bytecode layout; if scripts stop working after an update, wait for a release with a refreshed opcode map.
