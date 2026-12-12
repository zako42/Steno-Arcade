# CLAUDE.md — Steno Arcade (Godot 4 migration)

## What this project is

A community fork of Steno Arcade, a steno-typing rhythm game from 2017 (For All To Play +
Open Steno Project). The game currently targets **Godot 2.1**, which cannot run on Apple
Silicon. We are migrating it to **Godot 4.x**.

**The active work is defined in [docs/plans/godot4-migration.md](docs/plans/godot4-migration.md).
Read it before doing anything.** It lists the stages, the acceptance criteria for each, and
decisions already made. Don't re-propose alternatives it has already ruled out.

Work log: [docs/WORKLOG.md](docs/WORKLOG.md). Add an entry at the end of each working session.

## Repo layout (as of Godot 2.1)

| Path | Contents |
|---|---|
| `engine.cfg` | Godot 2 project file (becomes `project.godot` in Stage 2) |
| `Scenes/`, `Scripts/`, `Prefabs/`, `Sprites/`, `Fonts/`, `Music/` | Arcade shell: splash screen, menus, settings, shared popups |
| `Splash Screen/` | Main menu (game picker) |
| `Steno Hero/` | The rhythm game itself: `Scripts/`, `Prefabs/`, `Scenes/`, `Songs/` (`.lrc` lyrics + `Audio/*.ogg`) |
| `Scripts/MainInputBox.gd` | The `LineEdit` that receives steno output from Plover |
| `Steno Hero/Scripts/GameController.gd` | Song playback and lyric timing |
| `docs/plans/` | Delegation plans; finished ones move to `docs/plans/archive/` |

Domain-partitioned already (one folder per game/screen). Keep it that way.

## Git

- Remotes: `origin` = `zako42/Steno-Arcade` (ours), `lukesilva` = direct parent,
  `upstream` = `ForAllToPlay/Steno-Arcade`.
- Default branch is `master`. Never commit or push to `master` directly.
- One migration stage per branch: `migrate/stage-N-<slug>`. PR into our `master`; the
  maintainer merges after testing, then tags the merge `stage-N-<slug>`.
- **Raw converter/exporter output is always its own commit**, before any hand fixes.
- Never open PRs against `upstream` or `lukesilva` without the maintainer saying so.

## Rules for the migration

- **Parity before improvement.** Until Stage 5 is merged: no refactors, renames, style
  cleanups or new features. If you see something worth improving, add it to the "Later"
  section of `docs/WORKLOG.md` instead.
- **Don't use LukeSilva's commented-out scripts (`339eacd`) as the behaviour baseline.**
  Use upstream `5e4fc73` plus the `AccessibleFactory` stub (Stage 1). His commit disabled
  unrelated `_ready()` functions and branches.
- **Keep the `AccessibleFactory` call sites.** They map which controls get screen-reader
  names; Stage 7 makes them real.
- Godot APIs changed heavily between 2, 3 and 4. Look up every renamed API in the official
  docs (context7 `/websites/godotengine_en_stable`) rather than guessing.
- Ask before adding any dependency: Godot addons, test frameworks, Git LFS, tools.
- Ask before downloading Godot binaries or any other file.

## Environment

- Stages 0–2 need Godot **2.1.6**, an x86_64 program. Run it **under Rosetta on macOS**
  (tested working 2026-12-07). Keep it outside the repo, e.g. `~/Applications/Godot_v2.1.6.app`.
  Always launch with an **absolute** project path; a relative `-path .` opens the Project
  Manager instead:

  ```bash
  arch -x86_64 ~/Applications/Godot_v2.1.6.app/Contents/MacOS/Godot -path /Users/hoofni/projects/personal/Steno-Arcade      # game
  arch -x86_64 ~/Applications/Godot_v2.1.6.app/Contents/MacOS/Godot -e -path /Users/hoofni/projects/personal/Steno-Arcade   # editor
  ```

- Rosetta is removed in **macOS 28**: finish Stages 0–2 before upgrading. Fallback if Rosetta
  fails or is gone: an emulated x86_64 Linux VM (UTM, "Emulate" mode). Details in the plan's
  "Environment for Stages 0–2".
- **Running the game rewrites the tracked `Settings.ini`** (and on Retina saves double the
  window size). Revert it after every run with `git checkout -- Settings.ini`; never commit it.
- Stages 3+ run natively on macOS with Godot 3.x / 4.x universal builds.
- The steno input source is Plover, which types text into the focused `LineEdit`.
  Test real input with Plover, not just a keyboard.

## Testing

- Every stage PR includes the manual play-through checklist from the plan.
- From Stage 3: headless smoke test that loads every scene.
- From Stage 5: unit tests for pure logic (`.lrc` parsing, word matching, score/accuracy/
  streak/precision trackers). Test framework not yet chosen; ask before adding one.

## Licence note

Code is GPL v3. The music and art may be licensed differently (see Stage 7 of the plan).
Don't publish builds or assets anywhere until that is settled.
