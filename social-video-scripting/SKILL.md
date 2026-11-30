---
name: social-video-scripting
description: Plan and write scripts, hooks, on-screen text, captions and CTAs for short-form social videos and video ads (TikTok, Reels, Shorts, LinkedIn) built for retention and conversion.
---

# Social video scripting: hooks, retention, CTA, distribution

Use this skill whenever the task is to plan, script, rewrite, critique or package a social video post or video ad: an organic insight/tips video, a product promo, a demo cutdown, a UGC-style ad, a launch teaser, or a series. It covers the whole path from brief to a shootable/renderable script plus post copy and a test plan.

The core idea: on every feed platform the video is tested on a small audience first, and distribution expands only if people (1) stop instead of swiping, (2) keep watching, and (3) share/save/like. So the script is a sequence of retention decisions: every beat must earn the next one.

## Reference files (read when they apply)

- `references/human-scripting-process.md` — **read before drafting any script.** How experienced writers actually plan and write: idea mining, the one-sentence point, angle and emotion, beat outlines with the "but / therefore" check, ugly first draft, rewriting for the ear, removing machine-sounding copy, the director's pass, cold-read review, and a teardown method for reference videos. Follow its stages; SKILL.md §12 defines what to output.
- `references/niche-playbooks.md` — **read when the video is for a specific industry or audience.** Viewer mindset, platforms, formats, hook starters, proof, CTAs, compliance traps and promotion tactics for B2B SaaS, e-commerce/DTC, mobile apps, local businesses, real estate, travel/hospitality, coaches/consultants/founder-led brands, finance, health/fitness/beauty and education, plus a general distribution playbook and a method for researching any other niche.

## Context files (read first if they exist)

- `.agents/product-marketing.md` (or `.claude/product-marketing.md`): product, audience, positioning, customer language, voice and a Learnings log of what has already been tested. Created by the **product-marketing** skill. Use it to fill the brief and skip questions it already answers; don't re-propose angles its Learnings say lost.
- `about-me.md` and `voice.md` (project root): the presenter's background and how they talk. Created by the **voice-builder** skill. Write the spoken lines in that voice.

## Related skills in this repo

- **product-marketing**: build the shared context file before the first script for a new product.
- **voice-builder**: capture a founder's or presenter's voice so scripts sound like them.
- **social**: overall organic strategy, calendars and which platform/account to post from.
- **ad-creative**: ad angles, headline/primary text, and creative iteration when ads fatigue.
- **copy-editing**: sweep the VO and on-screen text for AI tells and flab before the read-aloud pass.
- **video**: choose and run a production approach (screen recording, AI avatar, AI footage, programmatic video).
- **short-form-ffmpeg-cookbook**: crop to 9:16, burn captions, trim/join hook variants and add music locally.

## Workflow

1. Brief (§1) → 2. Read `human-scripting-process.md`; if there's a niche, read its playbook in `niche-playbooks.md` (or run its "Researching any niche" method) → 3. Ideas and angle (§2) → 4. Beat outline with but/therefore check → 5. Hooks (§3) → 6. Draft with the structure (§4) → 7. Retention, length and CTA passes (§5–7) → 8. Rewrite for the ear and human voice → 9. Text, captions, safe zones (§8) → 10. Post package and promotion plan (§9 + the niche's promotion notes) → 11. Test plan (§10) → 12. Compliance (§11) → 13. Self-critique and deliver in the §12 format.

---

## 0. What the platforms actually reward (late 2026)

Treat these as the scoreboard the script is written for. Platforms change; re-check if a decision hinges on a detail.

- **Instagram Reels:** Adam Mosseri has named watch time, likes per reach and sends per reach (DM shares) as the top signals. Sends weigh most for reaching non-followers; replays count toward watch time. Originality is enforced: accounts that mostly repost others' work (even with watermark, border, credit or new captions) are removed from recommendations. Never post with another app's watermark.
- **TikTok:** completion rate and replays are the strongest signals; early retention decides whether the test batch expands. TikTok is also a search engine: it indexes caption text, on-screen text (OCR), spoken words (speech-to-text) and hashtags.
- **YouTube Shorts:** the first gate is **Viewed vs. Swiped Away** (YouTube Studio → Shorts analytics), then average view duration / % viewed. Loops can push % viewed above 100%. No click-through on thumbnails inside the feed, so the first frame is the thumbnail.
- **LinkedIn:** has a full-screen vertical video feed; most engagement is mobile. Native 30–90 s videos with burned-in captions do best organically; LinkedIn recommends 15–30 s for video ads. Reply to comments in the first hour.
- **Paid (Meta/TikTok/YouTube ads):** native-looking, creator-style, sound-on vertical creative beats polished TV-style spots. Creative is the biggest lever; ship multiple variants.

Universal consequences for every script:
1. The first 1–3 seconds decide distribution. Platforms read early swipe/hold within roughly the first 1.5–3 s.
2. Shorter is easier to complete; length must be earned by content. One idea per video.
3. Most feed viewing is muted (commonly cited: ~75–85% of mobile/Facebook video). Every video must make sense with sound off: burned-in captions + on-screen hook text. TikTok is the exception where sound-on is the norm — still caption it.
4. Shares/saves come from usefulness, identity ("this is so me"), or "my colleague needs this". Write for the send.

---

## 1. Intake: the brief (ask or infer before writing)

Collect, or state your assumption for, each of these. If the user is absent, infer and list assumptions at the top of the output.

| Field | Question |
|---|---|
| Goal | Organic reach/follows, saves/shares, profile visits, signups/trials, demo bookings, installs, sales? (One primary goal.) |
| Placement | TikTok, Reels, Shorts, LinkedIn, Meta ads, TikTok ads, YouTube in-stream? Organic or paid? |
| Audience | Who exactly, what job/role, what they already know, what they're scrolling past. |
| Awareness level | Unaware → problem-aware → solution-aware → product-aware → most-aware (Schwartz). Decides how much the hook names the product. |
| The one insight / promise | The single thing the viewer gets. If you can't say it in one sentence, the video is two videos. |
| Proof available | Real numbers, screenshots, customer quote, live product footage, before/after. |
| Format & assets | Talking head, voiceover + screen recording, UGC creator, motion graphics, text-on-B-roll, demo recorded from the real app. |
| Length target | See §6. |
| Brand constraints | Voice, banned claims, legal disclaimers, colors/fonts, account type (business accounts = commercial music only). |
| CTA | One action, matched to the goal (see §7). |

---

## 2. Pick the angle before the hook

Write 3–5 candidate angles for the same insight, then choose. Angle = the entry point into the viewer's head. Useful angle types:

- **Pain** — the annoying thing they do every week.
- **Outcome** — the result/transformation, shown first.
- **Mistake / myth** — "you're doing X wrong" / the common belief is false.
- **Contrarian** — a defensible claim that goes against the default advice.
- **Secret / mechanism** — the non-obvious reason something works.
- **Comparison** — old way vs new way, A vs B, cost of doing nothing.
- **Story** — a specific person, moment and stake.
- **Identity** — call out a precise group ("travel agents who still quote in Word").
- **Demonstration** — just show the thing working; the product is the hook.

For ads, keep the body constant and vary the angle/hook to test (see §10).

---

## 3. Hooks (first 0–3 s)

A hook has three layers that must agree and land together in the first 1–2 seconds:
1. **Visual hook** — first frame + motion. The first frame is the thumbnail; something must already be happening (motion, a face mid-sentence, the result on screen, a surprising object). Never open on a logo, a blank intro card, or "Hi guys".
2. **Text hook** — on-screen overlay, ~6–9 words, high in the frame inside the safe zone, readable in under 2 s. Put the search keyword here when relevant.
3. **Spoken hook** — the first line of the voiceover/talk, starting at frame 0 (no breath, no greeting).

A hook must do at least two of: **stop** (pattern interrupt), **open a loop** (curiosity gap), **qualify** (this is for you), **promise** (what you'll get). It must also be **honest** — the body must pay it off, or hold rate collapses (high hook rate + low hold rate = clickbait signal).

### Hook archetypes with fill-in templates

Write at least 8–10 hook options across different archetypes, then pick the top 3 to script/test.

| Archetype | Template | When it works |
|---|---|---|
| Result-first / showcase | [Show finished result]. "This took me [short time]." | Product/outcome is visual; strong for demos and ads. |
| Bold/counterintuitive claim | "[Common practice] is costing you [specific loss]." | Educational, B2B; must be defensible. |
| Mistake | "Stop [doing common thing]. Do this instead." | Tips content; viewers fear being the one doing it wrong. |
| Specific number | "[N] [things] that [specific outcome] (#[N] surprised me)." | Listicles; the number sets a progress bar. |
| Callout / identity | "If you [specific role/situation], watch this." | Niche B2B; filters the right audience in. |
| Question with stakes | "Why do [group] still [painful thing] in [year]?" | Only if the question is sharp; avoid yes/no questions. |
| Pain mirror | "POV: it's [time] and you're still [doing painful task]." | Relatable pain; UGC/ads. |
| Before/after | Split screen or hard cut: old way → new way in 2 s. | Transformations, tools, workflows. |
| Story cold-open | Start mid-moment: "Our client was about to cancel. Then…" | Case studies, founder stories. |
| Secret/mechanism | "The reason [X happens] isn't [obvious reason]." | Insight content that teaches a mechanism. |
| Native/reply | "Replying to [comment]: here's how we…" | Organic follow-ups; signals community. |
| Negative / warning | "Don't [do X] until you've seen this." | Use sparingly; must be justified. |

Hook rules of thumb:
- Specific beats general: odd/precise numbers, named roles, concrete times ("in 40 seconds", "every Friday at 6pm").
- Front-load the payoff noun. "Proposal in 2 minutes" before "Here's a tool that…".
- Cut every word that isn't doing work; if the spoken hook is over ~12 words it's usually too slow.
- Two or more shots/visual changes inside the first 5 s (Google's ABCD research links this to longer view time and recall).
- For brand/awareness ads, show the product or brand within the first 5 s (ABCD) — but as part of the story, not as an intro card.
- Banned openers: "Hey guys", "In today's video", "So…", logo stings, slow fade-ins, long establishing shots, context before the point.

---

## 4. Script structures

Choose one skeleton; all of them are Hook → (Bridge) → Value → Payoff → CTA underneath. The **bridge** (1 line connecting the hook to the body: why this matters / what you're about to show) is the most-skipped and most important beat after the hook.

### A. Insight / educational post (organic, saves + shares)
1. Hook (0–3 s): the claim or mistake.
2. Bridge (3–6 s): why it matters / cost of not knowing. Open a loop: "the third one is the one nobody does".
3. Value (6–35 s): 1 idea, delivered as steps, contrast or example. Each point = one visual change + one caption line.
4. Payoff (last 3–5 s): resolve the hook's promise with the strongest, most concrete point.
5. CTA: save/share/follow prompt matched to value ("Save this for your next quote").

### B. Listicle / numbered tips
Hook with the number → items in rising order of value (best last, tease it early) → payoff → CTA. Show a counter on screen (1/3, 2/3) as a progress bar.

### C. Myth-bust / contrarian
Myth stated → "here's why it's wrong" → evidence/demo → what to do instead → CTA.

### D. PAS — Problem, Agitate, Solution (ads, cold audiences)
Hook (problem in their words) → Agitate (concrete cost: time, money, embarrassment; in B2B, quantify the business cost rather than dramatizing) → Solution (product shown doing the job) → Proof → CTA.

### E. Direct-response UGC ad
Hook → Problem → Solution (product) → Value prop/mechanism → Social proof → CTA. Script both what is **said** and what is **shown** for every beat.

### F. BAB — Before, After, Bridge (transformations)
Before state → After state (show it) → the bridge (how: the product/process) → CTA.

### G. Product demo cutdown (SaaS)
Outcome first (the finished proposal/report/post) → "here's how" → 3 fast UI beats, one action each, zoomed and captioned → result again → CTA. A 90-second full tour is a post-click asset, not a feed ad; feed cut = 15–30 s.

### H. Story / case study
Cold open mid-moment → stakes → turning point → result with a number → lesson → CTA.

---

## 5. Retention engineering (the middle)

Run a retention pass over every draft:

- **Open loops:** promise something specific early that is only paid off later ("…and the last one saves the most time"). Close every loop you open.
- **Re-hooks every ~5–8 s** (short form) or at each section (long form): a new question, a surprising number, "but here's the catch", a reveal.
- **Pattern interrupts:** change something every 2–4 s in short form — cut, zoom, angle, B-roll, screen recording, graphic, sound effect, text emphasis. Purposeful, not random: each change should carry information.
- **Visual progress:** counters, checklists filling in, step numbers, progress bar.
- **Show, don't describe:** if a line describes something that could be shown, show it and cut the line.
- **Cut the windup:** delete the first sentence of every section and check if it still works (it usually does).
- **Payoff density:** viewers leave when they sense the wrap-up. Put the strongest point late, and make the CTA short (or fold it into the payoff).
- **Loopability (short form):** end on a line/visual that flows back into the first frame so autoplay replays feel seamless; replays count as watch time on Reels and Shorts.
- **Sound design:** music bed matched to energy, SFX on cuts/reveals; it also acts as an audio pattern interrupt.

---

## 6. Length and pacing

- Speaking rate for social VO: ~2.5–3 words per second (150–180 wpm). Budget words: 15 s ≈ 35–45 words; 30 s ≈ 75–90; 45 s ≈ 110–130; 60 s ≈ 150–170.
- Default targets (adjust to the account's own data after 30–60 days):
  - Single tip / one reveal / ad hook test: 7–15 s.
  - Standard insight or tips video: 20–45 s.
  - Story, tutorial, multi-step demo: 45–90 s (only if every beat earns its place; past ~75 s consider a series).
  - LinkedIn organic: 30–90 s. LinkedIn ads: 15–30 s.
  - Meta/TikTok ads: 9–30 s; make 6–15 s hook-heavy variants too.
- Shorter clips complete more; longer clips can win on total watch time. Length must be earned.

---

## 7. CTA

- **One** CTA per video, matched to the goal and the content:
  - Educational/tips → "Save this" / "Send this to [the person who…]" (feeds sends/saves) / follow for part 2.
  - Story/emotional → comment prompt with a specific question.
  - Product/ad → specific action + what happens next: "Start free — your first proposal takes 2 minutes."
- Say it and show it (VO + on-screen text match; Google ABCD: boost on-screen CTAs with audio).
- Short: under ~7 words on screen.
- On organic short-form, keep it light or fold it into the payoff; a long outro makes people swipe before the end and hurts completion. For ads, a final text overlay that stays native beats a polished TV-style end card.
- Optional soft early CTA ("follow for part 2") only if it doesn't stall the hook.

---

## 8. On-screen text, captions, safe zones, specs

- **Format:** 9:16, 1080×1920 for TikTok/Reels/Shorts/LinkedIn vertical. Shoot/render native vertical; don't letterbox 16:9.
- **Burned-in captions** on every video (designed, positioned, 1–4 words per chunk for punchy style or one short line for calm style), plus the platform's own auto-captions for accessibility. Highlight the key word in each line.
- **Safe zones** (keep text, faces, product, CTA out of UI overlays; preview every upload):
  - Instagram Reels ads (Meta): keep clear ~14% top, ~35% bottom, ~6% each side.
  - TikTok (1080×1920): roughly 108 px top, 320 px bottom, 60 px left, 120 px right; longer captions and ad add-ons shrink the safe area further.
  - YouTube Shorts: right-side action rail and bottom title/channel area; check with an overlay.
  - Practical universal zone: keep key content in the centre band; hook text in the upper-middle third, captions in the middle third (never the bottom 30%).
- **Text overlay hook:** 6–9 words, high-contrast, on screen from frame 0 for at least ~2 s.
- **Contrast & legibility:** bright, high-contrast visuals for small screens; minimum ~48–60 px text at 1080 width.

---

## 9. Post copy and discoverability

Deliver with every script:
- **Caption first line:** restates the hook or the search query, written the way people type it. Next lines add one extra insight or context; end with the CTA/question.
- **Keywords:** put the main keyword in (a) the spoken first line, (b) the on-screen hook text, (c) the first line of the caption. TikTok and other platforms read all three (speech-to-text + OCR). Don't keyword-stuff.
- **Hashtags:** 3–5 specific ones (Instagram caps at 5). Niche > broad.
- **Cover/first frame:** readable title within the safe zone (for grid/profile views).
- **Platform title/description** (YouTube Shorts title, LinkedIn post text): the LinkedIn post text above the video is what earns the stop; write it as its own hook.
- **Posting:** reply to comments in the first hour; pin a comment with the link/resource; post natively per platform (no cross-platform watermarks).

---

## 10. Testing and metrics

Always propose a test plan with the script.

- **Hook testing:** keep body, proof, offer and CTA constant; write 3–5 hooks with materially different entry points (pain, outcome, demonstration, callout, contrarian). Name the hypothesis for each.
- **Ad creative metrics (Meta, similar elsewhere):**
  - Hook rate (thumbstop) = 3-second plays ÷ impressions. ~25% average, 30%+ good (varies by placement/vertical).
  - Hold rate = ThruPlays (15 s) ÷ 3-second plays. Reference: DTC Meta feed medians around high-teens %, Reels a bit higher. Check the denominator before comparing benchmarks.
  - Then CTR, CPA, ROAS. Diagnose in order: low hook rate → fix first frame/hook; good hook, low hold → body doesn't pay off the promise; good hold, low CTR → CTA/offer; good CTR, low conversion → landing page.
- **Organic metrics:** Shorts Viewed vs. Swiped Away and average view duration; Reels average watch time, sends per reach, likes per reach, saves; TikTok 3-second retention, completion, rewatches, shares, search traffic.
- Read the **retention curve**: a cliff at 0–3 s = hook; a dip at a specific second = cut/tighten that beat; a bump = rewatch-worthy moment to reuse.
- Keep a **hook swipe file**: every hook tested, its hook rate/hold, and what it taught.
- Volume matters: plan several variants per concept, not one hero video.

---

## 11. Compliance and platform rules (check every time)

- **Music:** business/brand accounts on TikTok can only use the Commercial Music Library (or music you have licensed); the general library isn't cleared for commercial use. Instagram/YouTube business accounts have similar limits. Prefer royalty-free/licensed tracks for anything promotional.
- **AI-generated content:** TikTok (ads since July 2026), Meta ("AI info") and YouTube (altered/synthetic disclosure, plus auto-labels) require disclosure of realistic AI-generated people, voices or scenes. Turn on the platform's AI label when using AI avatars, voice clones or photoreal generated footage.
- **Originality:** don't repost others' clips; transform meaningfully, collaborate (Collab posts), or credit via platform tools. Remove watermarks from other apps.
- **Claims and endorsements:** substantiate numbers ("saves 5 hours a week" needs a basis); creator/testimonial ads need clear paid-partnership disclosure (FTC Endorsement Guides / local equivalents). No fabricated testimonials or reviews.
- **Demo data:** when screen-recording a product, use demo/seed data, never real customer data.

---

## 12. Output format

Deliver in this order:

1. **Brief & assumptions** (5–8 lines): goal, placement, audience, awareness level, the one promise, length, CTA.
2. **Angles considered** (3–5 one-liners) and the pick with a one-line reason.
3. **Hook bank:** 8–10 hooks across archetypes; mark top 3. For each top hook give text overlay / spoken line / first-frame visual.
4. **Script** as a timed two-column (A/V) table:

| Time | Visual (shot, motion, B-roll, screen, zoom) | On-screen text | VO / dialogue | SFX / music |
|---|---|---|---|---|
| 0:00–0:02 | … | … | … | … |

   Include word count and estimated runtime. Mark loops opened/closed and re-hooks.
5. **Variants:** the 2 alternate hooks spliced onto the same body (for testing); a 15 s cutdown if the main is longer; platform notes (e.g. LinkedIn post text, Shorts title).
6. **Post package:** caption (first line = hook/keyword), 3–5 hashtags, cover text, pinned comment, CTA link text.
7. **Test plan:** hypothesis per variant, metrics to watch, what result means what.
8. **Pre-publish checklist** (below), ticked.

### Pre-publish checklist
- [ ] Something is happening in frame 1; no logo/intro card/greeting.
- [ ] Visual, text and spoken hook agree and land within ~2 s.
- [ ] Text hook ≤ 9 words, inside safe zone, on screen ≥ 2 s.
- [ ] Makes complete sense with sound off (captions burned in, key words highlighted).
- [ ] One idea, one promise, paid off before the end; every opened loop is closed.
- [ ] A visual change every 2–4 s; no dead air; first sentence of each section cut-tested.
- [ ] Strongest point is late; CTA is one action, short, said + shown.
- [ ] Length fits word budget (~2.5–3 words/s) and the content earns it.
- [ ] Keyword in first spoken line, on-screen text and caption's first line.
- [ ] Safe zones checked per platform; 9:16 1080×1920 export.
- [ ] Music licensed for commercial use; AI disclosure set if applicable; claims substantiated; paid partnership labelled.
- [ ] Loop point: last frame flows into first (short form).

---

## 13. Critiquing an existing video or script

When asked to review, score each 1–5 and give the specific fix with rewritten lines:
Hook (stop / loop / qualify / promise) · First frame · Sound-off clarity · Bridge · Pacing & interrupts · Payoff vs promise · CTA fit · Length vs content · Safe zones/legibility · Discoverability (keyword in 3 places) · Compliance. If analytics are available, start from the retention curve and the hook/hold numbers and diagnose in the order in §10.

---

## 14. Production handoff

Shape the script for whatever will produce the video. Check the project for an existing pipeline, brand kit or video README first, and follow its colors, fonts and caption style.
- **Filmed (talking head / UGC creator):** give the creator the hook lines word for word, the body as bullet beats they can say naturally, a shot list, and the on-screen text separately for the editor.
- **Screen-recorded product demos:** write each UI beat as one action with one caption line, and say what to zoom on. Record with demo or seed data, never real customer data.
- **Programmatic / templated video (Remotion, HTML scenes, After Effects templates):** make the variable text (hook, captions, CTA) inputs or props, so hook variants render from one template. One scene per script beat.
- **Editor handoff (CapCut, Premiere, DaVinci):** export the A/V table plus an .srt of the captions, and mark the cut points and SFX cues.
