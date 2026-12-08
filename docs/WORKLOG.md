# Work log

Newest entries first. One entry per working session: what was done, decisions made,
what's next.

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

- (none yet)
