# Plan: Migrate Steno Arcade from Godot 2.1 to Godot 4

- **Status:** Not started
- **Created:** 2026-12-07
- **Branch convention:** one branch per stage (`migrate/stage-N-<slug>`), merged to `master` by the maintainer via PR
- **Tag convention:** tag the merge commit of each stage `stage-N-<slug>` so the conversion can be reviewed stage by stage

## Goal and why

Steno Arcade (a steno-typing rhythm game made by For All To Play with the Open Steno
Project) was last updated in 2017. It targets **Godot 2.1**, its published macOS build is
32-bit, and it does not run on current macOS. Godot 2.1 binaries exist only for x86, so on
Apple Silicon it only runs through Rosetta, which Apple is removing in macOS 28.

The goal is to move the project to **current stable Godot 4.x** so that:

1. It runs natively on Apple Silicon macOS (and on current Linux and Windows).
2. The community has a maintainable base to fix, extend, or add songs to.
3. The changes can be offered upstream to ForAllToPlay as a PR, or kept as a community fork
   if upstream doesn't respond.

The goal is **parity, not improvement**: the Godot 4 version should look, sound and play
like the 2017 game. Refactoring and new features come after parity.

## Starting point

This repo is a fork of [LukeSilva/Steno-Arcade](https://github.com/LukeSilva/Steno-Arcade),
which is a fork of [ForAllToPlay/Steno-Arcade](https://github.com/ForAllToPlay/Steno-Arcade).

Git remotes in the local clone:

| Remote | Repo | Use |
|---|---|---|
| `origin` | `zako42/Steno-Arcade` | Our fork; push here |
| `lukesilva` | `LukeSilva/Steno-Arcade` | Direct parent |
| `upstream` | `ForAllToPlay/Steno-Arcade` | Original; PR target |

Key commits:

| Commit | What |
|---|---|
| `5e4fc73` | Last upstream commit (June 2017). Original code with `AccessibleFactory` calls intact. |
| `339eacd` | LukeSilva: "Fix compilation error, add full unicode font support". Comments out every `AccessibleFactory` call (63 `.gd` files). |
| `9418a10` | LukeSilva: adds Noto Sans TC font (`Steno Hero/Fonts/NotoSansTC-Regular.otf`, OFL 1.1) |
| `3763de7` | LukeSilva: "Add basic Chinese correction support" (`Scripts/MainInputBox.gd`, `Steno Hero/Scripts/Line.gd`, several scenes) |

### Project facts

- `engine.cfg` (Godot 2's version of `project.godot`). Main scene:
  `res://Scenes/StenoArcadeSplashScreen.scn`. Autoloads: `StenoHeroGlobals`,
  `StenoArcadeGlobals`, `GameSettings`, `BackgroundMusic`. Base resolution 800×600,
  `stretch_mode="2d"`, `stretch_aspect="keep_height"`, texture filtering off.
- About 6,100 lines of GDScript in ~115 files. Mostly UI: 24 `extends Label`, 21
  `extends TextureButton`, 16 `extends TextureFrame`, 6 `extends PopupPanel`, 1
  `extends StreamPlayer`.
- **All scenes and most assets are Godot 2 binary formats:** 32 compressed `.scn` scenes
  (`RSCC` header), 414 `.tex` imported textures (only 38 source PNGs exist), 16+ bitmap
  `.fnt` fonts, 18 `.sbx` style boxes, `.smp` sound samples, a `.shd` shader and a `.sgp`
  shader graph. Only Godot 2 can read them, so the first conversion step must run in Godot 2.
- Steno input comes from a plain `LineEdit` (`Scripts/MainInputBox.gd`, a subclass added by
  LukeSilva). The game reads whatever text Plover types; no raw keyboard handling.
- Music is `.ogg` under `Steno Hero/Songs/Audio/`; lyrics and timing are `.lrc` files in
  `Steno Hero/Songs/`.

### Known problem 1: `AccessibleFactory`

The original code calls `AccessibleFactory`, a screen-reader module compiled into
ForAllToPlay's private engine fork
([ForAllToPlay/godot, branch `feat/accessibility`, `modules/accessible`](https://github.com/ForAllToPlay/godot/tree/feat/accessibility/modules/accessible/stub)).
Standard Godot doesn't have it, so the upstream code doesn't run. See
[upstream issue #2](https://github.com/ForAllToPlay/Steno-Arcade/issues/2).

API surface used at `5e4fc73`, across 60 files:

| Call | Count |
|---|---|
| `AccessibleFactory.clear(accessible)` | 60 |
| `AccessibleFactory.recreate_with_name(accessible, self, name)` | 38 |
| `AccessibleFactory.recreate(accessible, self)` | 21 |
| `AccessibleFactory.create_with_name(...)` | 2 |
| `AccessibleFactory.create(...)` | 1 |
| `accessible.set_name(name)` | 10 |
| `accessible.set_using_popup(bool)` | 4 |

Typical call site (`Splash Screen/Scripts/GameLogo.gd` at `5e4fc73`):

```gdscript
var accessible;

func _enter_tree():
	accessible = AccessibleFactory.recreate_with_name(accessible, self, "Steno Arcade");

func _exit_tree():
	accessible = AccessibleFactory.clear(accessible);
```

### Known problem 2: LukeSilva's fix over-reached

`339eacd` commented out more than the `AccessibleFactory` lines. It also commented out
whole `_ready()` functions, `if`/`else` branches, and replaced
`get("custom_constants/margin")` with `0` (and left typos like `#unc _ready():`). The game
starts, but some behaviour likely differs from the 2017 game. **Do not trust `339eacd` as
the baseline for script behaviour.** Use `5e4fc73` scripts plus a stub (Stage 1).

### Known problem 3: audio/lyric timing

`Steno Hero/Scripts/GameController.gd` drives lyric timing from the music player:

```gdscript
# line 79
streamOffset = musicPlayer.get_pos();
# line 128
var songPos = musicPlayer.get_pos() - streamOffset;
```

Godot 3 and 4 rebuilt the audio system. This is the part most likely to make the port
*feel* wrong even when everything "works".

## Pipeline

```mermaid
flowchart LR
    A["Stage 0<br/>Reference build<br/>(Godot 2.1 via Rosetta)"] --> B["Stage 1<br/>Restore scripts<br/>+ AccessibleFactory stub"]
    B --> C["Stage 2<br/>Godot 2 → 3<br/>(Rosetta, exporter)"]
    C --> D["Stage 3<br/>Runs in Godot 3.x<br/>(native Mac)"]
    D --> E["Stage 4<br/>Godot 3 → 4<br/>(converter)"]
    E --> F["Stage 5<br/>Parity in Godot 4"]
    F --> G["Stage 6<br/>Audio timing"]
    G --> H["Stage 7<br/>Accessibility,<br/>exports, upstream"]
```

Stages 0–2 need Godot 2.1.6, an **x86_64** program. On Apple Silicon it runs through
Rosetta. Stages 3+ run natively on Apple Silicon (Godot 3.5+ and 4.x ship universal macOS
builds).

## Environment for Stages 0–2

### Primary: Godot 2.1.6 under Rosetta on macOS

Tested 2026-12-07 on macOS 27.2.1 (Apple Silicon): the Godot 2.1.6 editor and the game
both run under Rosetta. The main menu, song select and gameplay drew correctly, typed text
was scored, music played, and **Tools → Export to Godot 3.0 (WIP)** is in the editor.
Steno input from Plover with real steno hardware was confirmed on 2026-12-08.

Setup:

1. Install Rosetta (the maintainer runs this; it accepts Apple's licence):
   `softwareupdate --install-rosetta --agree-to-license`
2. Download `Godot_v2.1.6-stable_osx.fat.zip` (about 38.5 MB) from the official archive,
   GitHub release `godotengine/godot-builds` → `2.1.6-stable`. Get the maintainer's approval
   before downloading.
3. Unzip it **outside the repo**, e.g. to `~/Applications/Godot_v2.1.6.app`. It is unsigned:
   clear the quarantine flag with `xattr -dr com.apple.quarantine <app>` or right-click → Open.
   It has the same bundle ID (`org.godotengine.godot`) as a current Godot install; that's fine.

Launch from the command line through Rosetta, always with an **absolute** project path. With
a relative path (`-path .`) it opens the Project Manager instead:

```bash
GODOT2=~/Applications/Godot_v2.1.6.app/Contents/MacOS/Godot
PROJ=/Users/hoofni/projects/personal/Steno-Arcade
arch -x86_64 "$GODOT2" -path "$PROJ"       # run the game
arch -x86_64 "$GODOT2" -e -path "$PROJ"    # open the editor
```

One log line is expected and harmless: `UNSUPPORTED (log once): POSSIBLE ISSUE: unit 0
GLD_TEXTURE_INDEX_2D is unloadable…` (Apple's OpenGL layer).

**Deadline:** Rosetta is removed in **macOS 28**. Finish Stages 0–2 (everything that needs
Godot 2) before upgrading to macOS 28. After Stage 2, Godot 2 is only needed to run the
Stage 0 reference build; keep a screen capture of it in case Rosetta goes away first.

### Fallback: emulated x86_64 Linux VM

If Godot 2.1.6 misbehaves under Rosetta (crashes, rendering or audio problems), or macOS 28
arrives first: a normal Linux VM on Apple Silicon is ARM and **cannot** run Godot 2.1, so use

1. **UTM in "Emulate" mode (QEMU) with x86_64 Debian/Ubuntu.** Slow, but fine for a few
   hours of conversion. Share the game folder into the VM, or `git clone` inside it and push
   stage branches back.
2. A short-lived x86_64 cloud VM, or any spare Intel/AMD machine.

Don't try to build Godot 2.1 from source for ARM; its toolchain is too old to be worth it.

### Version note

Use **2.1.6-stable** (the last 2.1 release). It has the Godot 3 exporter; 2.1.3 (the version
LukeSilva's README names) predates it.

### Known issue: the game rewrites `Settings.ini`

`Settings.ini` is tracked in git, and every run of the game rewrites it with the current
window size. On a Retina display it saves the size in physical pixels (e.g. 2400×1572
instead of 1200×781), so the next launch opens a window twice as large. During the
migration, revert it after each run (`git checkout -- Settings.ini`) and never commit the
change. Whether to stop tracking it is a post-parity decision (see `docs/WORKLOG.md`,
"Later").

## Stages

Each stage ends with: branch pushed to `origin`, PR opened against `zako42/Steno-Arcade`
`master`, a short entry in `docs/WORKLOG.md`, and the acceptance criteria below checked
off in the PR description.

### Stage 0: Reference build (Godot 2.1.6 via Rosetta)

**Goal:** a running copy of the game as close to the 2017 version as possible, to compare
against later. No commits to game files in this stage.

1. Open the project in Godot 2.1.6 at commit `3763de7` (LukeSilva's tip).
2. Music and Plover input under Rosetta are already confirmed (2026-12-07/08). If either
   stops working, switch to the fallback VM before going further.
3. Optional: export a macOS build (Export → Mac OSX; pick the 64-bit option if the dialog
   has one) and keep it outside the repo, e.g.
   `~/Applications/Steno Arcade (Godot 2 reference).app`. This needs the Godot 2.1.6 export
   templates, a separate download (ask first). Without it, the reference is simply the
   game run from Godot 2.1.6 at commit `3763de7`.
4. Play through: splash screen → Steno Hero → song select → one song → results → settings.
5. Record a 1–2 minute screen capture of one song with steno input (for timing comparison
   in Stage 6). Store it outside the repo; add the path to `docs/WORKLOG.md`.
6. Revert `Settings.ini` after each run.

**Acceptance criteria**

- [ ] The game runs from Godot 2.1.6 with working audio and Plover input.
- [ ] A reference export and a reference capture exist; their location is noted in the worklog.
- [ ] Any crashes or oddities seen are written in the worklog (these are pre-existing, not ours).

### Stage 1: Restore original scripts and stub `AccessibleFactory`

**Goal:** scripts behave like the 2017 code, accessibility calls stay in place but do
nothing, and the game runs in stock Godot 2.1.6.

1. For every `.gd` file changed in `339eacd`, restore it from `5e4fc73`:
   `git diff --name-only 5e4fc73 339eacd -- '*.gd'` lists them. Keep LukeSilva's intended
   changes from `3763de7` (`Scripts/MainInputBox.gd`, the `Line.gd` change) by re-applying
   `3763de7`'s `.gd` diff on top. Do **not** touch the binary scenes/fonts from his commits.
2. Add `Scripts/Accessibility/AccessibleFactory.gd`, a no-op singleton matching the table
   above: every factory method returns `null`; `clear()` returns `null`.
3. Register it as an autoload named `AccessibleFactory` in `engine.cfg`.
4. Guard the 14 `accessible.set_name()` / `accessible.set_using_popup()` call sites so they
   don't crash on `null`. Most already check `if(accessible != null)`; confirm each.
5. Fix the README line "Use Godot v2.1.3 to build" (it now needs 2.1.6, or gets removed once
   the port lands).

**Why a stub and not commenting out:** the call sites are a ready-made map of which
controls should be announced to screen readers, with their names. A stub keeps them alive
through both converters, and in Stage 7 one file changes to make accessibility real again.

**Acceptance criteria**

- [ ] `git grep -n '#.*AccessibleFactory'` returns nothing (no commented-out calls remain).
- [ ] The game runs in Godot 2.1.6 with no script errors in the output panel.
- [ ] Play-through from Stage 0 matches the reference build, or differences are explained
      in the PR (they should be improvements caused by restoring code `339eacd` disabled).

### Stage 2: Godot 2 → 3 export (Godot 2.1.6 via Rosetta)

**Goal:** a Godot 3 project with text scenes (`.tscn`), real image files and `project.godot`.

1. Use Godot 2.1.6's **Tools → Export to Godot 3.0 (WIP)** editor menu item into a
   **separate, empty folder** outside the repo. (`godot -h` in 2.1.6 lists no command-line
   option for it, so this step is done in the editor.)
2. Copy the result over the repo on the stage branch, so `git diff` shows the conversion.
   Delete Godot 2 files the export replaced (`engine.cfg`, `.scn`, `.tex`, …) in a
   **separate commit** from the export itself. That keeps the export commit reviewable.
3. Convert `.smp` samples to `.wav` if the exporter didn't.
4. Write down in the worklog anything the exporter warned about or skipped.

Commit the raw export output without fixing anything by hand. Fixes go in Stage 3.

**Acceptance criteria**

- [ ] `project.godot` exists; no `engine.cfg`, `.scn` or `.tex` files remain.
- [ ] Every scene listed in the old `engine.cfg` and every `preload(...)` path in the scripts
      resolves to a file that exists.
- [ ] The raw exporter output is its own commit.

### Stage 3: Get it running in Godot 3.x (native Mac)

**Goal:** runs in the latest Godot **3.x** stable, playable start to finish. Not polished.

Use the latest Godot 3.x stable (universal macOS build). Expected work:

- Remaining API renames the exporter missed (e.g. `TextureFrame` → `TextureRect`,
  `set_opacity` → `modulate.a`, `StreamPlayer` → `AudioStreamPlayer`,
  `add_user_signal` usage, the 114 string-based `connect()` calls).
- Bitmap fonts: if the `.fnt` conversion is broken, switch to `DynamicFont` using source
  font files. Find the original typeface (check the credits screen and the `.fnt`
  metadata). Noto Sans TC is already in the repo.
- Shaders: `Steno Hero/Shaders/WordTrackerShader.shd` and `PraiseLabelShader.sgp` (a shader
  graph) are Godot 2 shader formats. Rewrite them by hand in Godot 3 shader language.
- Layout scaling: map `stretch_mode="2d"` / `keep_height` to the Godot 3 equivalents.

**Out of scope:** UI polish, timing fixes, refactors. They'd be redone in Godot 4.

**Acceptance criteria**

- [ ] Starts with no errors in the Godot 3 debugger.
- [ ] Full play-through works: splash → song select → play a song with Plover → results →
      settings → back to menu.
- [ ] Settings persist across restarts (`Scripts/Settings.gd`, `Settings.ini`).

### Stage 4: Godot 3 → 4 conversion

1. In the latest Godot 4.x stable, dry-run first:
   `godot --path . --validate-conversion-3to4`. Save the output in the PR description.
2. Run `godot --path . --convert-3to4`. The converter skips files over 4 MB / 100,000 lines
   by default. `Steno Hero/Fonts/NotoSansSmall.inc` (about 4.4 million lines) and the large
   Noto `.fnt` will be skipped, which is fine: Stage 5 replaces bitmap fonts with the `.otf`
   directly.
3. Commit the raw converter output on its own, then fix until the project opens and runs.

**Acceptance criteria**

- [ ] The raw converter output is its own commit.
- [ ] The project opens in Godot 4 and the main scene runs without script errors.

### Stage 5: Parity in Godot 4

**Goal:** the Godot 4 version looks and plays like the reference build.

Likely problem areas:

- **Popups.** In Godot 4, `Popup`/`PopupPanel` are `Window`s. The 6 `PopupPanel` scripts
  (pause, results, lyrics, credits, options, overlay) and their `FocusCapturer.gd` focus
  logic will need rework. Embedded subwindows (the default) are probably the right choice.
- **Stretch/scaling.** Use `canvas_items` stretch with `keep_height`, base size 800×600.
- **Texture filtering.** Set project default to nearest, to match the old `filter=false`.
- **Fonts.** Use `FontFile` from source fonts (`.otf`/`.ttf`), not bitmap fonts.
- **Signals.** Converted `connect()` calls should use `Callable`s; check that nothing still
  goes through string method names that don't exist.
- **LineEdit input.** Check fast Plover bursts, multi-word strokes, backspaces/corrections,
  and LukeSilva's Chinese spacing logic in `MainInputBox.gd`.

**Acceptance criteria**

- [ ] Side-by-side with the Stage 0 reference build, every screen matches in layout and
      behaviour, or differences are listed in the PR with a reason.
- [ ] Windowed, fullscreen and resolution options all work.
- [ ] Every song in `Steno Hero/Songs/` loads and plays to the results screen.

### Stage 6: Audio and lyric timing

**Goal:** lyric timing feels as tight as the reference build.

Replace `musicPlayer.get_pos()` timing in `GameController.gd` with the pattern from the
Godot docs, "Sync the gameplay with audio and music":

```gdscript
var time = player.get_playback_position() \
	+ AudioServer.get_time_since_last_mix() \
	- AudioServer.get_output_latency()
```

The result can jitter backwards between frames; keep the max seen so far within a song.

**Acceptance criteria**

- [ ] Logged song position vs. `.lrc` timestamps stays within one frame (≈17 ms) over a
      full song. Write a small debug overlay or log for this; remove or flag it off before merge.
- [ ] Played with Plover against the Stage 0 capture, words don't feel early or late.

### Stage 7: Accessibility, exports, upstream

1. **Accessibility.** Re-implement the `AccessibleFactory` autoload on top of Godot 4's
   built-in screen-reader support (AccessKit: `Control.accessibility_name` and related
   properties). Most stub calls become setting `accessibility_name` on the control.
   Check with VoiceOver on macOS.
2. **Exports.** Add export presets for macOS (universal, ad-hoc signed for local use),
   Linux x86_64 and Windows x86_64. Notarized macOS builds for distribution need an Apple
   developer account; that's a separate decision.
3. **Upstream.** Contact ForAllToPlay (README lists `support@foralltoplay.com`), offer the
   PR, and point to issue #2. Before any public release, confirm the licence for the music
   and art (the repo says GPL v3, but the 2015 announcement mentioned CC BY-NC-SA 4.0 for
   assets, and songs are by third-party artists).
4. Update `README.md` with build instructions for Godot 4 and remove the Godot 2 note.

**Acceptance criteria**

- [ ] VoiceOver announces menu buttons with the same names the 2017 code used.
- [ ] A universal macOS build runs on Apple Silicon without Rosetta.
- [ ] README build instructions work from a fresh clone.

## Testing

There are no tests today. In order:

- **Every stage:** a manual play-through checklist (in the PR) and "no errors in the
  debugger" on startup.
- **From Stage 3:** a headless smoke test that loads every scene and quits
  (`godot --headless --path . --quit-after <frames>` with a small script). This catches
  broken resource paths after conversions.
- **From Stage 5:** unit tests for the pure logic: `.lrc` parsing, `Word`/`Line` matching,
  `ScoreTracker`/`AccuracyTracker`/`StreakTracker`/`PrecisionTracker`. **Decision pending:**
  GUT vs gdUnit4 vs a small homemade runner. Adding a test framework is a new dependency, so
  ask the maintainer first.

## Constraints and conventions

- **Parity first.** No refactors, renames, or "while I'm here" cleanups until Stage 5 is
  merged. Mixing them in makes the conversion impossible to review.
- **Raw converter output gets its own commit** in Stages 2 and 4, before any hand fixes.
- **One stage per branch/PR.** Don't start a stage until the previous one is merged.
- Look up Godot 3/4 APIs in the official docs; don't rely on memory for renamed APIs.
- No new dependencies (addons, plugins, tools) without asking.
- Large binary assets (fonts, audio) already in git stay as they are. Don't add Git LFS
  without discussing it first.

## Decisions already made

| Decision | Why |
|---|---|
| Port to Godot 4 rather than just re-exporting a 64-bit Godot 2 build | Godot 2 can't run on Apple Silicon without Rosetta; a Godot 4 base is something the community can maintain. |
| Chain 2 → 3 → 4 with the official tools, rather than rebuilding scenes by hand | Godot 2 is the only thing that can read the binary scenes and textures, and the converters keep all node layouts and properties. |
| Start from LukeSilva's fork | It contains the only community fixes and Chinese support. |
| Use `5e4fc73` scripts + a no-op `AccessibleFactory` stub, not LukeSilva's commented-out scripts | His fix also disabled unrelated code; the stub keeps the accessibility map for Stage 7. |
| Do Stages 0–2 with Godot 2.1.6 under Rosetta on macOS; emulated x86_64 Linux VM as fallback | Godot 2.1 is x86-only. Rosetta runs it (tested 2026-12-07) and is simpler than a VM, but is removed in macOS 28. |

## Open questions

- What typeface are the bitmap `.fnt` files made from, and is its source available?
- Licence of the music and art (see Stage 7).
- Test framework choice (see Testing).
