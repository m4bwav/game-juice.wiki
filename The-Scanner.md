`skills/juice-scan/scripts/juice_scan.py` is standard-library Python and read-only. It finds the engine, splits the code into functions, decides which functions are feel moments, and lists the feedback each one already has. The skill treats everything it prints as a lead to read, never as a verdict.

```sh
python skills/juice-scan/scripts/juice_scan.py <game-root> [--md] [--out FILE] [--max-files N] [--include-vendor]
```

| Option | Effect |
|---|---|
| `--md` | a Markdown moment map instead of JSON |
| `--out FILE` | also write the output to a file |
| `--max-files N` | stop after N files on a large repo |
| `--include-vendor` | scan `Plugins/`, `addons/`, `vendor/` too (skipped by default) |

## What it detects

- Engines: Unity, Godot, Roblox, web (Phaser, PixiJS), Pygame, LÖVE, Unreal, found from marker files such as `project.godot`, `ProjectSettings/` or `default.project.json`.
- Moments: input, movement, jump, attack, hit, death, pickup, score, UI, transition, camera, and for card games card play, card draw and turn.
- Feedback channels: visual, motion, camera, audio, UI, haptic and timing.
- Project findings: no coyote time, no jump buffer, no hit-stop, no shake toggle, no pitch variation.
- Risks: shake every frame, effects spawned every frame, a frozen time scale, full-screen flashes.

It skips tests, Unity Editor folders and predicate helpers (`isJumping()` is not a jump).

## The JSON

Top-level keys:

```text
tool version scanned_at root engine libraries files_scanned functions_seen vendor_dirs_skipped moment_counts moments project_flags findings risks note
```

One moment from the Godot sample:

```text
{
 "moment": "jump",
 "also": [],
 "file": "scripts/player.gd",
 "function": "jump",
 "line": 24,
 "lines": 5,
 "language": "gdscript",
 "feedback": {},
 "gaps": [
  "motion",
  "audio",
  "visual",
  "timing"
 ],
 "confidence": "high"
}
```

## It fails soft

On any error it still prints one JSON object with an `error` field and exits 0, so an agent reads the error instead of guessing a map:

```sh
python skills/juice-scan/scripts/juice_scan.py does/not/exist
```

```text
{"tool": "juice_scan.py", "version": "1.1.0", "error": "FileNotFoundError: not a directory: does/not/exist"}
```

The scanner carries its own version (1.1.0), separate from the plugin's.

## What it cannot see

It matches function names and calls, so a moment with an unusual name can be missed. Feedback wired outside code is invisible to it: scenes and prefabs, the Unity Inspector, animation events, audio mixers, Blueprints. The report lists these under "Not checked".
