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
- Installed Godot 2.1.6 at `~/Applications/Godot_v2.1.6.app`.

**Findings**

- Launch with an absolute `-path`; a relative one opens the Project Manager.
- Each game run rewrites the tracked `Settings.ini`; on Retina it stores double the window
  size. Reverted; see "Later".
- Music plays under Rosetta (confirmed by ear).
- 2026-12-08: Plover input with real steno hardware works under Rosetta.

**Next**

- Stage 0: play through, record the reference capture.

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
- **Song sort comparator returns an int (crash bug).** In
  `Steno Hero/Scripts/SongMetaDataProvider.gd`, `MetaDataComparer.metaDataSorter` does
  `return a.artist.nocasecmp_to(b.artist)`, which returns -1/1 (both truthy) instead of a
  bool. That makes `sort_custom` inconsistent when two songs share a difficulty but have
  different artists; likely cause of the intermittent crash with custom `.lrc` files in
  upstream PR #3. Fix: `return a.artist.nocasecmp_to(b.artist) < 0`. One line and it can
  crash the game, so consider doing it in Stage 1 as an exception to the parity rule.
- **User songs folder.** Songs are only read from `res://Steno Hero/Songs/`, which is packed
  into exported builds, so players can't add songs. After parity, also scan a user folder
  (e.g. `user://songs/` or a folder next to the executable) and load its files with
  `AudioStreamOggVorbis.load_from_file()`, `AudioStreamMP3.load_from_file()` (adds MP3
  support) and `Image.load_from_file()`. Call sites that use `load()` today:
  `Steno Hero/Scripts/GameController.gd:59`,
  `Steno Hero/Prefabs/LyricPopup/LyricPopupController.gd:56`,
  `Steno Hero/Scripts/SongSelection/AlbumArtController.gd:26`. Discovery is in
  `Steno Hero/Scripts/SongSelectionController.gd:14`. Possible companion: a helper script
  that makes word-timed `.lrc` files with forced alignment (e.g. WhisperX).
