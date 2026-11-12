Every change juice-apply makes sits behind a setting, so you can switch it off to compare, and so players who need less motion or no flashes get that. If the game has no settings, juice-apply adds a small settings hook first; if it has an options system, it reuses it and follows its naming.

## The defaults

| Setting | Default | What it does |
|---|---|---|
| Screen shake intensity | 100% (slider 0 to 100) | scales all shake and camera kick; 0 means off |
| Reduce motion | off, or on when the OS or browser asks (`prefers-reduced-motion`, Roblox `GuiService.ReducedMotionEnabled`) | shake 0, kick 0, head bob 0, tween durations halved, no parallax |
| Flashes | on, capped | flashes covering about a fifth of the screen or more stay at 3 per second or fewer, no saturated red flash; off turns them into a vignette or nothing |
| Hit-stop | on | off keeps every other channel |
| Haptics | on, with an intensity slider where the platform allows | |

Sources are WCAG 2.2 (SC 2.3.1, 2.3.3), the Xbox Accessibility Guidelines (117, 118) and the Game Accessibility Guidelines; the dated research is in [accessibility.md](https://github.com/m4bwav/game-juice/blob/main/skills/juice-apply/references/accessibility.md).

## Rules juice-apply keeps

- Effects never carry information alone: a red pulse for low health also gets an icon or a sound.
- Reduce motion lives in one place and is read everywhere.
- Every number is a named constant at the top of the script, with the report's starting value.
- With every toggle off the game plays exactly as before; juice never changes damage, score or collisions.
- Hit-stop and slow motion restore time on every path, including scene changes and death.
- Particles are pooled and stacking is capped.

## Undoing a change

`juice-changes.md` at the game root gets one entry per change: date, suggestion ID, files, constants with their values, the toggle, and how to revert (the toggle off, or the exact lines to remove). If the game is a git repo with uncommitted work, juice-apply suggests committing first.
