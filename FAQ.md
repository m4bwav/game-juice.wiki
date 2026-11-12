**Does it change my game's rules?** No. juice-apply keeps every effect out of damage, score and collision logic, and with every toggle off the game plays as before. juice-scan never edits anything.

**It answered "add coyote time" without using the skill.** Routing depends on the model. At release, short requests went to juice-apply in 3 of 3 runs, but 0 of 4 earlier the same day, and knowledge questions that name no juice term were often answered from memory. With the [AGENTS.md snippet](https://github.com/m4bwav/game-juice/blob/main/skills/juice-apply/references/AGENTS-snippet.md) in the game repo, all of these went 3 of 3.

**My game is a card game. Will it tell me to add coyote time?** No. juice-scan classifies the feel first; a polish-only game gets suggestions for reveals, card play, draws, turns and UI. Card play, card draw and turn moments were added in 1.1.0 after a field test on a Unity deckbuilder.

**Why did it miss a moment?** The scanner matches names and calls. A function with an unusual name, or feedback set up in a prefab, scene or animation event, is not seen. Tell the skill where the code lives; a miss is recorded as a learning.

**Will it install DOTween, Feel or GSAP?** Not without asking. It uses what the project already has, else plain engine APIs.

**Can it play the game to check the feel?** No. It runs the project's compile or lint check and the scanner again, then tells you what to try and which constant to tune first.

**Does it send my code anywhere?** No. The skills run locally and the scanner only reads files.

**My game is a mod or a level with no code.** juice-apply juices it through the engine's own data objects; see [Works with](Works-With#madnesswright).
