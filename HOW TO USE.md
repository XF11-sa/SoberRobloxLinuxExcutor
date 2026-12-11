# Paw Executor — how to use

This is a ready-to-run compiled application. Nothing needs to be built or
compiled. It runs Lua code inside Roblox Sober using the client's own Luau VM.

## 1. Install what it needs (once)

You need a Linux x86_64 desktop with:

```bash
sudo apt update
sudo apt install -y python3 flatpak
sudo apt install -y libqt6core6 libqt6gui6 libqt6widgets6
```

Then install **Sober** (the Roblox Linux client) as a flatpak and log in.

Extract this folder anywhere you like, but **the folder path must not contain
spaces** — for example `~/paw-executor/`. Spaces break the Linux preload file
the executor uses to load its agent into Sober.

## 2. Run it

Double-click **`Paw Executor.desktop`**, or run:

```
~/paw-executor/paw-executor
```

(That is the extracted folder itself — the `paw-executor` binary sits directly
inside it, next to this file.)

Keep the executor open while you play.

## 3. First launch / after a Sober update

The agent is loaded when **Sober starts**, not when this app starts. On every
launch the app writes its own preload path into the GNOME runtime and gives
Sober access to its files. So:

1. Exit Sober completely (close the game and the app).
2. Keep this executor open.
3. Open Sober again and join a game.

The executor detects the client and attaches by itself. The green label at the
top counts down 15 seconds and then shows `READY`. If it says `AGENT MISSING`,
it means Sober was opened before the preload was armed — repeat the three steps
above.

The app uses your system's normal sudo permission to place a compiled script inside Sober's sandbox.

## 4. Scripts

All scripts live in **`Ur lua scripts (here)/`** next to the app. They are
compiled Lua bytecode files (`*.pawc`), so the original Lua source is not
included. Click **open .lua** in the app, pick a `*.pawc` file, then press
**EXECUTE**. You can also type plain Lua into the editor and press **EXECUTE**.

## 5. What is in this folder

- `paw-executor` — the application binary (double-click the desktop entry)
- `Paw Executor.desktop` — launcher with `paw-icon.png`
- `libs-scripts to run it/` — runtime files the app needs: the in-client agent
  (`libpaw.so`), the helper CLI, the opcode map for this client build, and the
  compiled helper tools
- `Ur lua scripts (here)/` — your compiled scripts
- `HOW TO USE.md` — this file

## 6. When Roblox updates

Roblox client updates change its bytecode layout. The app will still open, but
scripts may be rejected by the verifier, I'll post a update given if i get the chance.
