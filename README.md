# Style Prompt Forger Skill

`style-prompt-forger` is a Codex/OMX skill for reverse-engineering reusable image-generation style prompts from reference images.

The workflow is intentionally serial:

1. Gemini analyzes the reference image and extracts a reusable Chinese style prompt ("焚诀").
2. The placeholder `[在此处替换为您想要生成的主体内容]` is replaced with the requested new subject.
3. GPT image generation consumes that prompt to generate the final image.
4. Failed outputs go back to Gemini for prompt revision, then GPT regenerates.

## Requirements

- Codex/OMX skill runtime.
- Chrome or Chromium running with DevTools Protocol on port `9222`.
- Gemini and ChatGPT already logged in in that browser profile.
- Hermes `agent-browser` available through `npx agent-browser --cdp 9222 ...`.

## Installation

Copy this repository folder into your Codex skills directory:

```bash
cp -R style-prompt-forger-skill ~/.codex/skills/style-prompt-forger
```

Then invoke it as:

```text
@style-prompt-forger
```

Provide a reference image and the target subject you want to generate.

## Source Reference

This skill was inspired by the Bilibili video:

- Title: `GPT焚决？给你反推焚决的焚决！基于 Gemini + GPT 的提取风格+生图的生图流程`
- Author: `咲凌_Arisa`
- URL: https://www.bilibili.com/video/BV1eKojBkE5e/
- Published: `2026-04-24 20:25:30 +0800`

The skill implementation is an independent Codex/OMX workflow based on the video's Gemini-to-GPT style-prompt extraction idea.
