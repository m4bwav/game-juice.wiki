game-juice is a set of three agent skills that study a game's code and suggest **juice**: the feedback that makes playing feel good without changing the rules. Screen shake, hit-stop, squash and stretch, particles, pitch-varied sound, UI that answers a press, coyote time and input buffering are all juice. The skills also flag the opposite problem: effects that hide the action, flash too often or cost frame time.

It runs in Claude Code, Copilot, Codex, Cursor and any other agent that reads Agent Skills. Current version: 1.3.5.

## The three skills

| Skill | Ask it | It leaves behind |
|---|---|---|
| juice-scan | "make my game feel better", "why does combat feel flat" | `juice-report.md`, ranked suggestions with file, function, principle, numbers and a code sketch |
| juice-apply | "apply S-03", "add coyote time" | the change in your code behind a toggle, and a revert note in `juice-changes.md` |
| juice-principles | "what is hit-stop?", "how much shake is too much?" | an answer from 28 principles and 14 lenses, with sources and starting numbers |

More on each: [The skills](The-Skills).

## Where to go next

- New here: [Getting started](Getting-Started).
- What the scanner sees and misses: [The scanner](The-Scanner).
- The settings every change goes behind: [Toggles and accessibility](Toggles-and-Accessibility).
- Using it next to sfxwright, ludowright, grindwright, madnesswright, unity-agent or roblox-agent: [Works with](Works-With).
- Questions: [FAQ](FAQ).
