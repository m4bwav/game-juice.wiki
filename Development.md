## Tests

```sh
python tests/check_scan.py
python tests/check_skills.py
```

`check_scan.py` runs the scanner against six sample games in `tests/fixtures` and a missing path:

```text
ok   godot-platformer: godot, 8 moments, findings ['no_coyote_time', 'no_hit_stop', 'no_jump_buffer']
ok   roblox-obby: roblox, 6 moments, findings ['no_coyote_time', 'no_hit_stop', 'no_jump_buffer']
ok   phaser-shooter: phaser, 4 moments, findings ['no_hit_stop']
ok   pygame-dodge: pygame, 4 moments, findings ['no_coyote_time', 'no_hit_stop', 'no_jump_buffer']
ok   unity-brawler: unity, 5 moments, findings ['no_hit_stop', 'no_pitch_variation', 'no_shake_toggle']
ok   unity-deckbuilder: unity, 3 moments, findings []
ok   fail-soft
PASS
```

`check_skills.py` checks structure, companion files, manifests, links and public-safety text guards:

```text
ok: 3 skills, companions, manifests, links and text guards
```

Both run in CI on Ubuntu and Windows with Python 3.9 and 3.13.

## Evals

Each skill's cases are in `evals/evals.json` and its runs in `TESTS.md`. They run with `claude -p` and `--plugin-dir` on a fresh copy of a sample game, three runs per case, and pass only on evidence: the Skill call in the trace, the files and diff left behind, and the reply. Two juice-principles cases pass only with the AGENTS.md snippet and stay listed as failing until they pass without it.

## Releases

`scripts/pack.py` builds the release zip, the `.plugin` file, a mail-safe zip and the install prompt; pushing a `v*` tag runs the release workflow. Rules for agents working in the repo: [AGENTS.md](https://github.com/m4bwav/game-juice/blob/main/AGENTS.md).
