## juice-scan

Read-only. It runs `juice_scan.py` ([The scanner](The-Scanner)), opens every high and medium confidence moment, confirms what feedback really exists (including calls made through an audio manager or a signal), and classifies the game first: real-time control, simulated space, or polish only. A card or turn-based game gets presentation suggestions, not jump timing.

It scores each suggestion for impact and effort (1 to 3 each) and groups them:

- Quick wins: impact 2 or more, effort 1. Pitch variation, hit flash, a press scale on buttons, coyote time, hit-stop.
- Medium changes: effort 2. A trauma shake system, squash and stretch, pooled particles, a count-up score.
- Signature moments: one to three per game, effort 3.

Each suggestion names a file and function that exist, the technique, the principle by ID (`P-04`), starting numbers and an engine code sketch. The report ends with over-juice and accessibility findings and a list of what it could not check.

## juice-apply

Edits your code, one suggestion per change set unless you ask for a batch. The order of work:

1. Pin down the suggestion (from the report, or by running the scanner for a direct request; it never guesses a location).
2. Add a settings hook if the game has none: at least `shakeScale`, `reduceMotion`, `hitStop` and `flashes` ([Toggles and accessibility](Toggles-and-Accessibility)).
3. Implement in the named function, numbers as constants, every effect gated on its setting, and time restored on every path after a hit-stop or slow motion.
4. Run the project's check, re-run the scanner, and append to `juice-changes.md`.

It keeps juice out of game rules: with every toggle off, damage, score and collisions behave as before. It adds no packages (DOTween, Feel, GSAP) without asking and never removes existing feedback without asking.

## juice-principles

Answers questions with no code involved. Its knowledge base is 28 principles (`P-01` to `P-28`) and 14 lenses (`J1` to `J14`), written in its own words with citations to Swink's *Game Feel*, Schell's *The Art of Game Design*, Hodent's *The Gamer's Brain*, Rogers' *Level Up!*, Gregory's *Game Engine Architecture* and talks such as "Juice it or lose it" and "The Art of Screenshake". No book text is included.

## Engines

Full references: Unity (C#), Godot 4 (GDScript), Roblox (Luau), web (Phaser, PixiJS, GSAP) and Pygame. Short notes: LÖVE, Unreal, Defold, GameMaker. The web sketches use the Phaser 3 API and were not checked against Phaser 4.

## Each skill keeps itself current

Every skill is an evergreen unit: an `evergreen.json` with a due date, a RESEARCH file of dated findings, LEARNINGS, and evals. When a skill is past due it says so and refreshes its research in the same session.
