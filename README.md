# code-cartoon-video

An agent skill that builds a **code-driven 2D cartoon video from an empty folder**, with no hand-drawing and no black-box video generator. Works with **Claude** (Claude Code / Claude app) and **OpenAI Codex**.

Stack: [HyperFrames](https://github.com/heygen-com/hyperframes) (HTML to MP4) + FFmpeg + free Microsoft edge-tts voices (ElevenLabs optional).

Workflow covered A to Z: environment setup, measured style, still-first, storyboard, voiceover (incl. Arabic diacritics), walk cycle and easing, 1 fps contact-sheet QA, camera and color, sound design, 720p draft then final, and saving a reusable channel skill. Includes the 11 prompts, a bug catalog and a production checklist.

Based on a tutorial by Abdo Builds Things, extended with HyperFrames details and production practices.

## Install

**Claude Code**
```bash
git clone https://github.com/DSMohamed/code-cartoon-video.git
cp -r code-cartoon-video/skills/code-cartoon-video ~/.claude/skills/
```

**Codex** (check your version's docs for the skills path)
```bash
cp -r code-cartoon-video/skills/code-cartoon-video ~/.codex/skills/
```
Or copy `AGENTS.md` and `skills/code-cartoon-video/SKILL.md` into your project root.

## Requirements
Node.js 22+, FFmpeg, HyperFrames (`npx skills add heygen-com/hyperframes`), optional: ElevenLabs account (free voices work via `edge-tts`), and a coding agent that can view images.

## License
MIT
