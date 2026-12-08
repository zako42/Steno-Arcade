Use Godot v2.1.3 to build


![Steno Arcade](/icon.png)

http://store.steampowered.com/app/449000/

http://foralltoplay.com/

support@foralltoplay.com

### Steno Arcade

Steno Arcade is a suite of arcade games designed to teach and drill steno fundamentals in an immersive, addictive, responsive, and interactive way.

### About

Steno Arcade has been developed by For All To Play in partnership with the Open Steno Project.

---

## Godot 4 migration (this fork)

This fork is migrating Steno Arcade from **Godot 2.1** (2017) to **Godot 4**.

**Why:** the published game targets Godot 2.1. Its macOS build is 32-bit and doesn't run
on current macOS, and Godot 2.1 itself only runs on x86, so the project can't even be
opened on Apple Silicon Macs. A Godot 4 version runs natively on current macOS, Linux and
Windows, and gives the steno community a base it can maintain, fix and add songs to.

**Approach:** keep the game the same, change the engine. The 2017 project is converted
step by step with Godot's official tools (Godot 2 → 3 → 4), fixing what breaks at each
step. Improvements and new features come only after the Godot 4 version plays like the
original.

**Status:** planning. See the [migration plan](docs/plans/godot4-migration.md) for the
stages and their acceptance criteria, and the [work log](docs/WORKLOG.md) for progress.

**Lineage:**

- [ForAllToPlay/Steno-Arcade](https://github.com/ForAllToPlay/Steno-Arcade): the original
  game by For All To Play with the Open Steno Project.
- [LukeSilva/Steno-Arcade](https://github.com/LukeSilva/Steno-Arcade): made the game run on
  stock Godot 2.1 and added Chinese input support.
- This fork: the Godot 4 port. Once it works, it will be offered back to ForAllToPlay.

The original code's screen-reader support depended on a custom Godot module that was
never published ([upstream issue #2](https://github.com/ForAllToPlay/Steno-Arcade/issues/2)).
The port keeps those hooks and will connect them to Godot 4's built-in screen-reader
support.

**Licence:** the code is GPL v3 (see `LICENSE.md`). The licence of the music and art is
being confirmed with the original authors before any builds are published.
