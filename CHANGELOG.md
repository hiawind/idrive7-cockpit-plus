# Changelog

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
