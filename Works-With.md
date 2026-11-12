game-juice works on its own. These plugins call it, or are called by it, when they are installed. For each one: what passes between them, an example, and when the pair is worth having.

## sfxwright

[sfxwright](https://github.com/m4bwav/sfxwright) makes and checks sound effects. game-juice decides where a sound belongs; sfxwright makes it.

**Handoff.** juice-apply hands sfxwright the hit, pickup and UI events that need a sound or a variation set. It then reads sfxwright's `sounds.json`: takes marked `picked: true` are the clips, and `randomize` gives the starting pitch and volume ranges, which become juice-apply's named constants.

**Example.** The report says the coin pickup has no sound. sfxwright makes six coin variations; juice-apply wires them in with a random pick and a pitch range, behind the game's audio setting.

**Without it**, juice-apply adds pitch variation to the clips the game already has.

## ludowright

[ludowright](https://github.com/m4bwav/ludowright) reviews game design: rules, balance, dominant strategies. It leaves feel to game-juice.

**Handoff.** A ludowright finding about feel gets `category: feel` and `handoff: juice-scan`. juice-scan picks it up and turns it into suggestions with files and numbers.

**Example.** ludowright finds that combat lands weakly although the damage numbers are fine. It marks the finding as feel; juice-scan finds no hit-stop and no flash in `take_damage` and ranks both as quick wins.

**Use both when** a game feels wrong and you don't yet know whether the cause is the rules or the feedback.

## grindwright

[grindwright](https://github.com/m4bwav/grindwright) keeps a game moving across work lanes. Its feel lane runs through game-juice.

**Handoff.** grindwright picks feel work and calls juice-scan or juice-apply. The report and `juice-changes.md` stay in the game repo, where the next session reads them.

**Example.** A session runs juice-scan, applies the quick wins one change set at a time, and leaves the owner a note to play and tune the hit-stop constant, since feel is settled by play.

**Use both when** the game is a long project and juice is one lane among many.

## madnesswright

[madnesswright](https://github.com/m4bwav/madnesswright) mods MADNESS: Project Nexus. A level built with SceneTools has no game code to add shake or hit-stop to.

**Handoff.** juice-apply's lesson L-002 covers this case: juice the level through the engine's own data objects (destructibles, togglables, built-in sound names, flash on hit), keep it cosmetic so fights play the same, and put the toggle and counts as named constants in the level generator.

**Example.** The Nexus Prominence level got shootable glass, lamps and screens that swap to a broken state with a sound and a flash, while bullets still reach enemies behind them. It passed the owner's play test and went to the Steam Workshop on 2026-11-11.

## unity-agent and roblox-agent

[unity-agent](https://github.com/m4bwav/unity-agent) and [roblox-agent](https://github.com/m4bwav/roblox-agent) own engine work. juice-apply uses them as its check after a change: unity-agent-headless for a Unity compile check, roblox-agent-checks for selene and luau-lsp. Without them it runs the engine's own command or says how to check by hand.
