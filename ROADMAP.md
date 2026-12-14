# LiquidHUD roadmap

Ideas to build next. Each one has a GitHub issue labelled [`roadmap`](https://github.com/NikoAgera/LiquidHUD/labels/roadmap), where we discuss it before building.

## Optional animations ([#29](https://github.com/NikoAgera/LiquidHUD/issues/29))
**Off by default.** Layered windows redraw completely on every animation frame, which costs CPU.
- [x] Overlay grows out of the thin bar on hover and shrinks back slowly (v14, #33)
- [x] macOS genie-style open / close (v15, #35)
- [ ] Numbers count up and down smoothly
- [ ] Mini graph draws in smoothly
- [ ] CPU/RAM value pulses when it goes red (over 85 %)
- [x] On/off setting (v14). Still to do: *Off / Subtle / Full*

## v17: Dynamic Island, prayer times and Spotlight (planned)
Inspired by desktop mods like Wizzly. These images are **rendered previews only**; none of this is in `LiquidHUD.ps1` yet.

![Compact island: pill-shaped bar with now playing, stats and prayer countdown](docs/images/v17-island.png)
![Hover: the island expands with media controls, system card and prayer times](docs/images/v17-island-hover.png)
![Spotlight: search apps and files, calculator, quick actions](docs/images/v17-spotlight.png)

- [ ] **Dynamic Island look:** the bar becomes a pill. Hover expands it (reuses the v15 genie animation) into a media card, a system card (CPU / GPU / RAM bars + graph) and a prayer-times card
- [ ] **Now playing:** title, cover and play / pause / skip through Windows media controls (works with Spotify, browsers and other players)
- [ ] **Prayer times:** countdown to the next prayer by JAKIM zone, with a month cached offline
- [ ] **Spotlight:** search apps and files, quick maths, quick actions (game overlay, lock, sleep, settings). Hotkey probably `Ctrl+Alt+Space`, because Windows and PowerToys Run already use `Alt+Space`
- [ ] **Disk** stat (read / write and % busy)
- [ ] Every new piece gets its own tick in **Overlay shows**. Unticked = not collected at all, same as today. The expanded island follows the same ticks

## Maybe later
- [ ] More tray-icon info: a tiny live CPU meter drawn inside the icon
- [ ] Per-game profiles (a different position or metrics when a specific game is in front)
- [ ] Temperatures (need a driver or admin rights, so check what's possible first)

## Dropped
- ~~Big widget enhancements (#28)~~: the big widget was removed in v13 (#31). LiquidHUD is overlay-only now.

## Done
See the changelog in the [README](README.md#changelog).
