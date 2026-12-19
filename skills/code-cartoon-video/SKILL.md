---
name: code-cartoon-video
description: Build a code-driven 2D cartoon video from an empty folder (HyperFrames, FFmpeg, free Microsoft edge-tts voices or optional ElevenLabs): style measurement, stills, storyboard, voiceover, animation, camera, SFX, QA, render, and reuse.
---

# Code-Driven Cartoon Video (A to Z)

Use this skill whenever the user wants a short cartoon / animated story video (YouTube Shorts, Reels, TikTok, long-form) made WITHOUT hand-drawing and WITHOUT a black-box AI video generator. The video is produced by writing code that renders frames, so every element (character colors, backgrounds, camera, timing) stays consistent and is editable.

Source: workflow from the Arabic tutorial by Abdo Builds Things, extended with HyperFrames specifics and production practices (marked **[Added]**).

---

## Compatibility (hybrid skill)

This skill is agent-neutral and works in both **Claude** (Claude Code / Claude app skills) and **OpenAI Codex** (skills or `AGENTS.md`). Throughout, "the agent" means whichever coding agent is running it. Both need: file read/write, shell access, and the ability to view generated images (for stills and contact sheets). If the agent cannot view images, ask the user to look at stills/contact sheets and report defects.

Where this says "channel skill", Claude users save a skill folder; Codex users save the same content as a skill folder or append it to the project `AGENTS.md`.

---

## 0. Core principles (never break these)

1. **Code, not a black box.** Write HTML/CSS/GSAP (or SVG/canvas) compositions that a renderer plays frame by frame (24-30 fps). Do not ask a video model to "generate the video".
2. **Measure, don't opine.** For style, extract concrete numbers (hex codes, stroke width, ratios), never vague taste words.
3. **Still first, motion later.** Always approve a static frame before animating. A bad concept discovered after hours of animation is the most expensive mistake.
4. **One action per shot.** Every shot in the storyboard has exactly one clear action.
5. **Self-audit before showing.** The agent must inspect its own output (contact sheet) and fix defects BEFORE presenting a build.
6. **Draft small, finish big.** 720p draft for iteration; 1080p/4K only after approval.
7. **Save what you learn.** Every rule, color, and fixed bug goes into a reusable channel skill so each new episode is faster and stays on-style.
8. **Explain as you go for beginners.** One sentence before each setup step.

---

## 1. Tools and what each does

| Tool | Role |
|---|---|
| Coding agent: Claude Code (desktop app, Code tab) or Codex (CLI / app / IDE) | The agent that writes and runs everything. The video used Claude Code on a paid Claude plan (~$20/month Pro); Codex needs a ChatGPT/OpenAI plan or API key. Check current pricing. |
| HyperFrames (HeyGen, open source, Apache 2.0) | Renders HTML compositions to deterministic MP4 via headless Chrome + FFmpeg. **[Added]** Requires Node.js 22+ and FFmpeg. |
| FFmpeg | Encoding, audio mixing, frame extraction for contact sheets. |
| Node.js | Runtime for HyperFrames. |
| edge-tts (free, default) | **[Added]** Free voiceover with Microsoft neural voices, no account or API key: `pip install edge-tts`. Uses Microsoft's online read-aloud service, so it needs internet. |
| ElevenLabs (optional, paid) | Voiceover used in the tutorial (~$6/month Starter tier; check current pricing). Use it only if you want its voices. |
| Pixabay (or similar) | Free sound effects (clock tick, footsteps, etc.). **[Added]** Check each file's license. |

**[Added] HyperFrames quick facts**
- Compositions are HTML files with data attributes (`data-composition-id`, `data-start`, `data-duration`, `data-track-index`, `data-width`, `data-height`). No React, no build step.
- Animation libraries must be *seekable* (GSAP timelines, CSS, WAAPI, Lottie, Three.js, Anime.js) so any frame can be rendered deterministically: same input gives the same output.
- CLI loop: `npx hyperframes init <name>` then `lint`, `preview` (live reload in browser), `render` (MP4). Also `doctor` for diagnosing setup.
- HyperFrames ships agent skills: `npx skills add heygen-com/hyperframes` (then `/hyperframes` to author, `/hyperframes-cli` for the dev loop; in Codex, invoke the skill by name or via `$`). Install them so the agent writes valid compositions. Check the project docs at hyperframes.heygen.com if a command has changed.

---

## 2. Phase 1: Empty folder and environment setup

1. Open your coding agent (Claude desktop > **Code** tab, or Codex CLI/app) and select a NEW EMPTY folder.
2. **Keep the folder out of OneDrive / iCloud / Dropbox.** Sync causes slowdowns, storage bloat, and file conflicts (renders create many large files).
3. Send the environment-check prompt (Prompt 1 below).
4. Confirm at the end: Node.js (22+), FFmpeg, HyperFrames installed and `doctor` passes.

**Prompt 1: Environment check**
> I'm a beginner. Check what's missing on my machine to make code animations: Node.js, FFmpeg, and HyperFrames. Install what's missing, explain each step in one sentence before doing it, and tell me at the end what is ready.

**[Added]** If using free voices, also have the agent install `edge-tts` (`pip install edge-tts`) and confirm it can list voices.

---

## 3. Phase 2: Visual style (measured) and the first still frame

### 3.1 Measure the style
User supplies **5 reference images** of drawings they like.

**Prompt 2: Style measurement**
> These are drawings I like. Tell me what they have in common: five colors with their hex codes, line thickness, shadow shape, head size relative to the body, and whether the space is crowded or empty. Don't give your opinion, measure.

Output to record in the style sheet: 5 hex colors, stroke thickness (px at 1080p), shadow style, head-to-body ratio, scene density.

### 3.2 First static character
**Prompt 3: First still**
> Make one still image, not a video: a simple boy with a circular black head and white eyes standing in a classroom, in the style you measured.

### 3.3 Fill the world + color hierarchy
**Prompt 4: Classroom details and red outfit**
> Fill the space: students sitting and writing, windows, a clock on the wall, a map, a bookcase, and a sign reading "Quiet, Exam." Put the boy in red and keep everything around him in calm colors. Don't change the boy's appearance.

Rules:
- **One saturated accent color on the hero** (red hoodie) against muted surroundings so the eye lands on him instantly.
- **Dense, populated rooms** perform better than empty ones (the host credits populating the room as a key view driver).
- Lock the character spec once approved: head shape/color, eye style, outfit color. "Don't change the boy's appearance" must be repeated in every later prompt.
- Any text in the scene (signs) must fit inside its object; check for overflow.

Gate: **user approves the still before moving on.**

---

## 4. Phase 3: Story, storyboard, voiceover

### 4.1 Story
Keep it short and punchy (example: ~1 minute). Structure: setup, twist/hook, escalation, punchline. Example story: a boy has one minute left on an exam with a blank paper; time freezes for everyone except him; he walks past frozen classmates and a mid-air paper airplane to peek at the top student's paper; it turns out that student didn't study either; time resumes, the airplane hits the teacher, the whole class looks at him.

### 4.2 Shot-by-shot storyboard (stills only)
**Prompt 5: Storyboard**
> Here is the scene shot by shot, with each shot having one action. 1: classroom during an exam, everyone writing, the boy's paper is blank. 2: the wall clock stops. 3: he points in front of a classmate's face, and the classmate is frozen. 4: he walks among frozen students, with a paper airplane suspended in mid-air. 5: he looks at the smartest student's paper. 6: what is written on the paper. 7: time resumes, the airplane hits the teacher, and the whole class looks at him. Make one still image for each shot first, with no movement.

Gate: user approves the full still sequence (this is the cheapest point to change the story).

**[Added] Shot-list template** (keep in `shots.md`): shot #, one-line action, camera (wide/close/OTS), duration (s), narration line, SFX cues, color state (full / desaturated).

### 4.3 Voiceover (free by default, ElevenLabs optional)
Pick ONE voice engine for the whole series and keep it consistent:

| Engine | Cost | Notes |
|---|---|---|
| **edge-tts** (default) | Free, no key | Microsoft neural voices through the `edge-tts` Python package. Needs internet. |
| Azure Speech (official Microsoft) | Free tier, then paid | Needs an Azure account and key; check current free-tier limits. |
| Piper or another open-source offline TTS | Free | Works offline; check which languages have voices. |
| ElevenLabs | Paid (tutorial used Starter) | The tutorial's choice; best for expressive voices. |

**Free workflow with edge-tts [Added]**
```bash
pip install edge-tts                      # add --break-system-packages if pip refuses
edge-tts --list-voices | grep -E "ar-EG|en-US"   # find voices
edge-tts --voice ar-EG-ShakirNeural --text "النص هنا" --write-media audio/vo/vo_01.mp3 --write-subtitles audio/vo/vo_01.vtt
edge-tts --voice en-US-GuyNeural --rate=-5% --text "Text here" --write-media audio/vo/vo_01.mp3
```
- Good starting voices: Arabic (Egypt) `ar-EG-ShakirNeural` (male) and `ar-EG-SalmaNeural` (female); English (US) `en-US-GuyNeural`, `en-US-AriaNeural`, `en-US-JennyNeural`. Run `--list-voices` to confirm what is currently available.
- Tune with `--rate=-10%` (slower) and `--pitch=-5Hz`; keep the same voice and settings for every episode.
- The optional `.vtt` subtitle file gives word/sentence timings that help sync animation and captions.
- edge-tts is an unofficial client for Microsoft's online service: free and keyless, but check Microsoft's current terms before using it commercially, and have a fallback (Azure Speech, Piper or ElevenLabs).

**Rules for any engine**
- Choose language and accent deliberately (e.g. Arabic/Egyptian, English/American).
- **Arabic: add diacritics** (hamza, sukun, shadda, harakat) to the script so pronunciation and dialect don't glitch. This matters for edge-tts too.
- **Listen to every generation fully.** Catch repeated words, garbled syllables, wrong stress. Regenerate bad takes.
- Final audio durations drive the animation timing (time the animation to the audio, never the reverse). Measure with `ffprobe -v error -show_entries format=duration -of csv=p=0 file.mp3`.
- **[Added]** Name files by shot: `vo_01.mp3`, `vo_02.mp3`; keep an `audio/` folder with `vo/`, `sfx/`.
- **[Added]** Faceless/voiceless variant: the host also ran a no-voice English channel; for pure visual comedy skip VO and use on-screen text + SFX.
- **[Added]** HyperFrames' own CLI also lists `tts` and `transcribe` helpers; check `npx hyperframes --help` and its docs for what your version supports.

---

## 5. Phase 4: Animation, movement quality, and automated QA

### 5.1 Movement rules
**Prompt 6: Walk cycle and easing**
> Raise his hips slightly so his leg extends while walking. Keep the foot on the ground planted in place until the body passes over it, then lift it. Make every movement start gently and slow down before stopping.

Checklist:
- Legs extend properly (no permanent bent-knee "sneak walk").
- Planted foot stays fixed to the ground until the body passes over it (no foot sliding).
- **Ease in and ease out** on every movement (GSAP easings such as `power2.inOut`).
- No crossed legs at the end of a walk; clean idle pose on stop.
- Layering/z-order: hair or objects behind another character must not look like ears or stick out of heads.

### 5.2 Contact-sheet self-audit (mandatory before every showing)
**Prompt 7: Contact sheet self-check**
> Before showing me any version, extract an image from every second, put them all on one page, and look at them. Check for a foot not touching the ground, something covering something important, crossed legs, and text going outside its place. Fix what you find, then show me.

**[Added]** Implementation hint: `ffmpeg -i draft.mp4 -vf "fps=1,scale=480:-1,tile=5x4" sheet.png`, then view the image. For fast action, also sample 2 to 4 fps around the key moments. Repeat until clean.

### Known bug catalog (check every time; append new ones)
| Bug | Fix |
|---|---|
| Bent-knee sneak walk | Raise hips, extend legs, proper stride |
| Foot floating / sliding | Plant foot until body passes over it |
| Text spills off sign | Resize/wrap text to fit object |
| Crossed legs at end of walk | Define a clean stopping pose |
| Girl's hair behind someone looks like ears | Fix layer order / hide or reposition |
| Repeated or garbled word in VO | Re-generate and re-listen |
| Abrupt, mechanical motion | Add easing to every move |
| Empty / dull room | Add background characters, props, windows, map, bookcase |

---

## 6. Phase 5: Camera and color

**Prompt 8: Camera angles and desaturation**
> Cut the scene to the narration: a wide shot of the classroom, a close-up on the clock stopping, a close-up on the boy and his classmate, and from behind the boy's shoulder as he looks at the paper. In every shot, move the camera inward very slowly. As soon as the clock stops, drain the color from everything except the boy.

Rules:
- Do NOT leave a single static wide camera for the whole video. Vary shot types: **wide, close-up, two-shot, over-the-shoulder**.
- Every shot gets a **slow push-in** (small scale/translate over the shot duration, eased).
- Cut on the narration beats.
- **Desaturate everything except the hero** at the "freeze" moment (CSS `filter: grayscale()`/saturate on the world layer, hero layer exempt). Restore color when time resumes.
- **[Added]** Keep hero on a separate layer/track so the color separation and camera move don't affect each other.

---

## 7. Phase 6: Sound design and draft render

**Prompt 9: Sound effects and timing**
> In the folder are sound files: clock tick, footsteps, and narration. Play the clock ticks from the start of the scene, and cut all sounds at once as soon as time stops. After that, only the boy's footsteps, each step timed with his foot landing.

Rules:
- Place SFX files (clock tick, footsteps, whoosh, narration) inside the project folder first.
- Use **silence as an effect**: hard-cut all sound at the freeze moment.
- Footsteps sync to the exact frame the foot lands (use the animation's foot-contact times).
- **[Added]** Mix levels: narration loudest and clear; SFX ~10-15 dB under voice; no clipping. Avoid copyrighted music; use royalty-free or properly licensed audio and keep license notes in `assets/LICENSES.md`.

**Prompt 10: Draft first**
> Output a 720p draft version first. When I tell you it's good, output the final version.

Draft = 720p for speed. Final = 1080p (or 4K) only after explicit approval. **[Added]** For vertical Shorts use 1080x1920 (9:16); for standard YouTube use 1920x1080 (16:9).

---

## 8. Phase 7: Review, then save the channel skill

Watch the full draft. Re-check: is the hero instantly visible, is the room populated, is the walk natural, are camera angles varied, does the audio land on beats?

**Prompt 11: Save channel Skill**
> Write everything we agreed on into a Skill named after my channel: colors with hex codes, the boy's look, the walk, camera rules, sounds, and every mistake we fixed. Before any new scene, read it first.

The channel skill should contain: 5 hex colors, stroke/shadow rules, head-to-body ratio, character spec (look, outfit), walk-cycle mechanics, easing rules, camera rules, color-grading rules, audio cues and mix levels, voice settings, render settings, the bug catalog, and the shot-list template. Result per the host: new episodes take about 1 hour instead of 3-4 hours and keep a distinct style instead of generic templates.

**Reuse example (new scene):** apply the same style to a new idea, e.g. a family dinner where everyone can hear the boy's thoughts. Start from the saved skill: still, storyboard, VO, animate, QA, render.

---

## 9. Full production checklist

- [ ] Empty folder, outside synced drives
- [ ] Node 22+, FFmpeg, HyperFrames installed; `doctor` OK
- [ ] 5 references measured (hex, stroke, shadow, ratio, density)
- [ ] Hero still approved (red accent hero, muted world)
- [ ] Room populated and props/text checked
- [ ] Storyboard stills approved, one action per shot
- [ ] VO generated (edge-tts free or ElevenLabs), diacritics added (Arabic), every clip listened to
- [ ] Animation timed to audio; easing everywhere; feet planted
- [ ] Contact-sheet audit run and defects fixed
- [ ] Camera: varied shots + slow push-ins; desaturation beat
- [ ] SFX placed; silence beat; footsteps synced
- [ ] 720p draft approved
- [ ] Final 1080p/4K render
- [ ] Channel skill updated with new rules/bugs

---

## 10. [Added] Publishing, growth, and cost notes

- **Cost in the tutorial:** roughly $26/month (Claude Pro ~$20 + ElevenLabs Starter ~$6). **[Added]** With edge-tts the voiceover is free, so the only paid piece is your coding-agent plan. Verify current prices.
- **Claimed results (the host's own, treat as anecdotes, not guarantees):** a faceless channel monetized in about five weeks, 1.8M+ views, about $2,155 ad revenue in the first 12 days after monetization with roughly 55% from a single video; the first 1M+ views earned $0 because YouTube monetization (1,000 subscribers and 4,000 watch hours) wasn't approved yet; about 1 in 5 videos outperformed the average; one early video got ~1,000 views while a later one reached ~330,000 after improving characters, setting, walk cycle, and camera angles.
- Expect variance: a few videos carry most views. Ship consistently, iterate on quality.
- **Hook in the first 2 seconds**: open on the conflict (blank exam, one minute left).
- Titles/thumbnails: hero in red against muted background doubles as a strong thumbnail; one clear emotional beat.
- **Disclosure/policy:** check YouTube's current policies on altered/synthetic content and reused or mass-produced content; make each video meaningfully original; credit and license all audio.
- Voice: if cloning or using a real person's voice, get consent.
- Keep project structure: `project/{style.md, shots.md, scenes/, audio/vo, audio/sfx, assets, renders/draft, renders/final, LICENSES.md}`.

---

## 11. Operating procedure for the agent (when this skill is invoked)

1. Ask only what's missing: story idea, language/accent, aspect ratio, reference images (5), whether a channel skill already exists (if yes, read it FIRST).
2. Run phases in order; stop at each approval gate (hero still, storyboard stills, VO, 720p draft).
3. Before showing any render, run the contact-sheet audit and fix defects.
4. Never change the approved character look unless asked.
5. At the end, update or create the channel skill (as a skill folder for Claude, or as `AGENTS.md`/a skill for Codex) with new rules and fixed bugs.
6. If a HyperFrames command fails, run `doctor`, check the docs/skills, and fix rather than switching tools.

Note: the source summary says "12 prompts" but lists 11; if the user knows a 12th (likely a final-render or new-scene prompt), add it to Section 8 or 11.
