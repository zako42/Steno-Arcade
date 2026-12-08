# Work log

Newest entries first. One entry per working session: what was done, decisions made,
what's next.

## 2026-12-07 — Rosetta test

**Done**

- Installed Rosetta and tested Godot 2.1.6 (`Godot_v2.1.6-stable_osx.fat.zip`) on macOS
  27.2.1, Apple Silicon. Both the game and the editor run under Rosetta: main menu, song
  select and gameplay draw correctly, typed text is scored.
- Found **Tools → Export to Godot 3.0 (WIP)** in the 2.1.6 editor. `godot -h` lists no
  command-line option for it.
- Updated the plan and CLAUDE.md: Rosetta first, emulated x86 VM only as fallback.

**Findings**

- Launch with an absolute `-path`; a relative one opens the Project Manager.
- Each game run rewrites the tracked `Settings.ini`; on Retina it stores double the window
  size. Reverted; see "Later".
- Not yet checked: audio output and Plover input under Rosetta.

**Next**

- Move Godot 2.1.6 out of the temporary folder to `~/Applications/Godot_v2.1.6.app`.
- Stage 0: check audio and Plover, play through, record the reference capture.

## 2026-12-07 — Project setup

**Done**

- Forked `LukeSilva/Steno-Arcade` to `zako42/Steno-Arcade`; added `upstream` and
  `lukesilva` remotes.
- Wrote the migration plan: [plans/godot4-migration.md](plans/godot4-migration.md).
- Added `CLAUDE.md` and a project-intent section to `README.md`.

**Findings**

- No existing Godot 3/4 port anywhere (forks, web). Only LukeSilva's fork has real changes.
- LukeSilva's `339eacd` commented out all `AccessibleFactory` calls but also disabled
  unrelated `_ready()` functions and branches. Plan uses upstream `5e4fc73` scripts + a stub.

**Next**

- Set up an emulated x86_64 Linux VM (UTM) and download Godot 2.1.6 (Stage 0).

## Later

Ideas and improvements deferred until after parity (Stage 5):

- `Settings.ini` is tracked in git but rewritten by every run, and on Retina it stores the
  window size in physical pixels (doubles each launch). Stop tracking it and/or fix the
  size calculation in `Scripts/Settings.gd`.
