# AI skills

Reusable skills for Claude (and other agents that read `SKILL.md` files), focused on planning, scripting, producing and promoting social video. Each skill lives in its own folder with a `SKILL.md` that has a `name` and `description` in its frontmatter, followed by the instructions and any `references/`.

## Skills

### Original

| Skill | What it does |
|---|---|
| [`social-video-scripting`](social-video-scripting/SKILL.md) | Plans and writes scripts, hooks, on-screen text, captions and CTAs for short-form social videos and video ads (TikTok, Reels, Shorts, LinkedIn), built for retention and conversion. Includes a hook library, script structures, retention techniques, platform specs and safe zones, compliance notes and a test plan with hook/hold-rate metrics. |
| ↳ [`references/human-scripting-process.md`](social-video-scripting/references/human-scripting-process.md) | How human scriptwriters plan and write: idea mining, the one-sentence point, beat outlines with the "but / therefore" check, writing for the ear, removing machine-sounding copy, review and teardown methods. |
| ↳ [`references/niche-playbooks.md`](social-video-scripting/references/niche-playbooks.md) | What to make and how to promote it in 10 niches (B2B SaaS, e-commerce, apps, local business, real estate, travel, coaches/founders, finance, health/fitness/beauty, education), a general distribution playbook, and a method for researching any niche. |

### Adapted from open-source skills (MIT)

| Skill | What it does | Source |
|---|---|---|
| [`product-marketing`](product-marketing/SKILL.md) | Builds a shared context file (product, audience, positioning, customer language, voice, Learnings) that the other skills read. Run it first on a new product. | coreyhaines31/marketingskills |
| [`voice-builder`](voice-builder/SKILL.md) | Interviews the author and studies 3–5 writing samples to create `about-me.md` and `voice.md`, so scripts and posts sound like them. | charlie947/social-media-skills |
| [`social`](social/SKILL.md) | Organic social strategy and content: what to post, which format and account, calendars, repurposing, short-form video notes. | coreyhaines31/marketingskills |
| [`ad-creative`](ad-creative/SKILL.md) | Ad angles, hooks, headlines and primary text for Meta, TikTok, LinkedIn and Google, with test hypotheses and fresh angles when creative fatigues. | coreyhaines31/marketingskills |
| [`video`](video/SKILL.md) | Chooses and runs a production approach: screen recording, AI avatar, AI-generated footage or programmatic video (Remotion and similar). | coreyhaines31/marketingskills |
| [`copywriting`](copywriting/SKILL.md) | Landing and product page copy (where video traffic lands), with claims you can support. | coreyhaines31/marketingskills |
| [`copy-editing`](copy-editing/SKILL.md) | Seven-sweep editing that tightens copy and removes AI tells; use it on voiceover and on-screen text. | coreyhaines31/marketingskills |
| [`short-form-ffmpeg-cookbook`](short-form-ffmpeg-cookbook/SKILL.md) | Local FFmpeg commands: crop to 9:16, burn in captions, trim/join clips, music under voice with ducking. | vargHQ/skills |

Changes made to the adapted skills: cross-references now point to skills in this repo (skills not included link to their upstream source), paid hosted-service routes were removed, and each has an attribution note. Licenses are in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

## How they fit together

1. **product-marketing** → context file about the product and audience
2. **voice-builder** → how the presenter talks (optional, for founder-led or talking-head video)
3. **social** / **ad-creative** → what to post or run, and where
4. **social-video-scripting** → the script, hooks, captions, post package and test plan
5. **copy-editing** → sweep the spoken and on-screen copy
6. **video** + **short-form-ffmpeg-cookbook** → produce and export the video
7. **copywriting** → the landing page the video sends people to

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

3. Add the skill to the table above. If it's adapted from someone else's work, keep their license in `THIRD_PARTY_NOTICES.md` and add an attribution note.
