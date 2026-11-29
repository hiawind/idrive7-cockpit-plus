# Changelog

## 1.0.2

- **Feature**: the top-center 5AU turn card now shows the current maneuver's 6-lane guidance
  inside a 400x150 card (`turnCardLanes`, default on). It reuses `drawLaneRow()` from the HUD
  renderer, highlights the recommended lane, and only draws a row that belongs to the maneuver
  (`lanes.dtd` vs `guide.dtd` within 350 m; a `next_int` row without a matching destination
  distance is rejected). The card is kept above the ETA capsule (max Y 474).
- **Fix**: the left-stalk BC button is `operationColumnStalks = 0x40` (64) on G20/G30. Only that
  value may start a click; turn-signal / high-beam / wiper stalk positions (1, 4, ...) are adopted
  as the new rest instead of being counted. This stops signaling and other stalk movements from
  cycling the right widget.
- **Fix**: one physical BC press reaches both `Light` channels (`IndicatorSteeringColumn` /
  `IndicatorSteeringColumnComplete`). A shared 500 ms stalk window now dedupes them, so one press
  can no longer advance two pages (e.g. TPMS -> OFF -> Media). The window is independent of the
  existing 420 ms cross-source (Kombi) dedupe.
- **Tests**: BC cases now use 64 (not 4), assert that a 1/4 turn-signal pulse is ignored, and assert
  that both stalk channels within 200 ms count once. The turn-card test checks the 150 px card and
  its lane pixels.

## 1.0.1

- **Perf**: `inspectClusterSlotConfig()` caches the parsed `cluster-render.conf` /
  `cluster-render.local.conf` against both files' mtime and size. The render path ran two
  `readFileSync` calls on every tick (4 Hz, 20 Hz during a lane animation); it now runs two `stat()`
  calls, and an edited config is still picked up on the next tick.
- **Perf**: animation frames pass `hudOnly` to `OverlayRenderer.render()`; the 50 ms lane-arrow timer
  now redraws the HUD alone instead of re-drawing and re-diffing every cluster widget.
- **Docs**: the README and `docs/GITHUB_SETUP_ZH.md` point at this fork
  (`hiawind/idrive7-cockpit-plus`) instead of the upstream feed; versions in the component table
  follow the fork's `1.0.x` line. `package.json` names the repository, and the test suite now fails
  when the docs drift away from it.

## 1.0.0

- Fork baseline: namespaced ids (`id7_cockpit_plus_fork`, `cockpit-fullview-fork`), real sha256 for
  the companion tool, `__pycache__` removed, version line restarted at 1.0.0.
