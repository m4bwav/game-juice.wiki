New to this? Do these in order, skipping any you already have.

1. Python 3.9 or later. Skip if `python --version` prints 3.9 or later; otherwise see [Install Python](Install-Python). Nothing else is needed.
2. The plugin, as in [Install](#install) below.

Stuck? See [Troubleshooting](Troubleshooting).

## Install

Claude Code:

```sh
claude plugin marketplace add m4bwav/game-juice
claude plugin install game-juice@game-juice
```

Other agents: clone the repository and link each folder under `skills/` into your agent's skills folder (`~/.agents/skills`, or `.claude/skills` inside a game repo). The [README](https://github.com/m4bwav/game-juice#install) has the shell and PowerShell lines. Each [release](https://github.com/m4bwav/game-juice/releases/latest) also carries a zip, a `.plugin` file for Cowork and an install prompt.

## First run

Open your game's repository and ask:

> Make my game feel better.

juice-scan runs its scanner, reads the code behind each lead and writes `juice-report.md` at the game root. On the sample Godot game in the repository (`tests/fixtures/godot-platformer`) the scanner part gives this map:

```sh
python skills/juice-scan/scripts/juice_scan.py tests/fixtures/godot-platformer --md
```

```text
| Moment | File | Function | Line | Has | Gaps | Conf. |
|---|---|---|---|---|---|---|
| hit | scripts/player.gd | `take_damage` | 29 | - | timing, visual, camera, audio, ui, haptic | high |
| pickup | scripts/coin.gd | `collect` | 13 | - | audio, visual, motion, ui | high |
| jump | scripts/player.gd | `jump` | 24 | - | motion, audio, visual, timing | high |
```

The report turns those leads into numbered suggestions (`S-01`, `S-02`...) grouped as quick wins, medium changes and signature moments.

## Apply one

> Apply S-01.

juice-apply states its plan in two or three lines, waits for a yes, then edits the named function. Every number becomes a named constant, every effect checks a setting, and an entry lands in `juice-changes.md` saying how to undo it. It runs the project's own check (a compile, lint or `--check-only`) and the scanner again, and tells you which constant to tune first in play.

## Ask why

> What is hit-stop and how long should it be?

juice-principles answers from its principles file with a starting number and the source it comes from.

## Optional: the AGENTS.md snippet

Short requests such as "add coyote time" sometimes get answered without the skill. Pasting [the snippet](https://github.com/m4bwav/game-juice/blob/main/skills/juice-apply/references/AGENTS-snippet.md) into the game repo's `AGENTS.md` made those requests go through juice-apply in every eval run. See [FAQ](FAQ).
