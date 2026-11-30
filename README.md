# AI skills

Reusable skills for Claude (and other agents that read `SKILL.md` files). Each skill lives in its own folder with a `SKILL.md` that has a `name` and `description` in its frontmatter, followed by the instructions.

## Skills

| Skill | What it does |
|---|---|
| [`social-video-scripting`](social-video-scripting/SKILL.md) | Plans and writes scripts, hooks, on-screen text, captions and CTAs for short-form social videos and video ads (TikTok, Reels, Shorts, LinkedIn), built for retention and conversion. Includes a hook library, script structures, retention techniques, platform specs and safe zones, compliance notes and a test plan with hook/hold-rate metrics. |

## Using a skill

- **Claude Code:** copy the skill folder into `.claude/skills/` in a project, or into `~/.claude/skills/` to use it everywhere.
- **Claude apps:** upload the skill in Settings → Capabilities → Skills (zip the skill folder first).

Then ask for the task in plain words (for example, "write a 30-second Reel script for our new feature") or call the skill by name.

## Adding a skill

1. Create a folder named after the skill in kebab-case.
2. Add a `SKILL.md` with frontmatter:

   ```markdown
   ---
   name: my-skill
   description: One sentence on when to use it.
   ---
   ```

3. Add the skill to the table above.
