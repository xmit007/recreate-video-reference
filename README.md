# Recreate Video Reference

A reusable Codex skill for recreating a video from an attached reference clip. It helps map each shot and animation beat, then match timing, framing, camera motion, captions, overlays, transitions, and sound as closely as the available tools allow.

## What it does

- Distinguishes an exact copy, an edit of the original, and a faithful remake.
- Uses the source clip as the authority for shot order, motion, text, audio, and technical settings.
- Creates a timed shot plan and continuity notes before rendering.
- Compares the finished render with the reference at matching timestamps.
- States clearly that a generated remake cannot be guaranteed pixel-identical.

## Use the skill

Attach the source video and ask for a recreation, for example:

`@recreate-video-reference Recreate this clip, matching its timing and animation as closely as possible.`

For a pixel-identical result, use the original file unchanged. A newly generated or re-rendered video can differ in frames, motion, sound, timing, or compression.

## Repository contents

- `SKILL.md` — the skill instructions and workflow.
- `references/recreation-workflow.md` — detailed analysis, planning, and comparison guidance.
- `agents/openai.yaml` — skill display metadata.
- `assets/icon.svg` — skill icon.

## Install

Clone this repository and place the folder in your configured Codex skills directory. Keep `SKILL.md` at the skill folder root and retain the `references/`, `agents/`, and `assets/` folders.

No license is included.
