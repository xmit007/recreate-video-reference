# Reference-to-Video Workflow

## Inspect and log the source

Use the source file directly. Prefer `ffprobe` and `ffmpeg` when available:

```bash
ffprobe -v error -show_streams -show_format -of json input.mp4
ffmpeg -i input.mp4 -vf "fps=1/2,scale=240:-1,tile=4x" -frames:v 1 contact-sheet.jpg
```

The contact sheet is for locating changes, not for judging fine detail. Inspect each shot at full resolution and sample more densely around actions, cuts, and text changes. Build a timestamped log with one row per shot or meaningful animation beat. Record the start and end time, shot scale, camera angle and movement, subject movement, background, lighting, typography, overlay positions, transition, narration, and sound.

Separate camera movement from subject movement. For example, record “camera pushes in while the island remains centered” rather than “island gets bigger.” Note motion direction, path, speed, easing, pauses, and synchronization with narration. Repeated assets should keep consistent proportions, orientation, color, and screen position.

Transcribe narration exactly when it matters. Mark word or phrase timing for kinetic captions. Record font appearance, capitalization, line breaks, outline or shadow, alignment, and safe margins. Identify music and effects by start time, length, and relative loudness. Keep the original tracks when the user wants them retained.

## Plan before rendering

Prepare a shot plan before making the video. Use explicit timestamps and measurable positions where possible (for example, subject centered in the lower third; title fixed near the top edge). Include a continuity sheet for characters, locations, props, interface cards, colors, and recurring title treatments.

Make a rough animatic or still-frame layout first when the project has many cuts or overlays. Compare it against matching reference timestamps before refining animation. For 3D or composited scenes, hold camera, lighting, and object transforms steady between the planned keyframes; use interpolation only where the reference shows continuous motion. Do not add unobserved camera shake, extra objects, text, or transitions.

## Render and compare

Match source dimensions, orientation, frame rate, and running time. Avoid unnecessary frame-rate conversion. Keep separate layers for scene imagery, overlays, captions, and audio so timing and placement can be corrected without rebuilding every shot.

Create a second contact sheet from the render at the same timestamps as the source. Compare shot order, composition, subject size, camera angle, overlay location, and color. Review motion at normal speed and around each cut; still-frame similarity alone misses animation differences. Check caption timing and audio sync. Fix the largest mismatch first and repeat the comparison.

If the user requires the exact same pixels, use the source file itself and avoid re-encoding. Any new generation or re-rendering can change pixels, motion, sound, compression, or timing. Do not promise exact equivalence from a generated remake.

## Sample profile: attached island-animation clip

- Measured file properties: portrait 720 × 1280 pixels, 30 fps, about 76.87 seconds, H.264 video.
- Sampled visual content: three small tropical islands surrounded by turquoise water; the islands are associated with YouTube, TikTok, and Instagram using colored nameplates and counters.
- Sampled motion and staging: wide island views alternate with closer island views; characters, building activity, and a rocket or launch structure appear. Interface cards and a multi-step moon-goal list appear over or near the islands.
- Sampled text treatment: a bright lime season/day header remains near the top; large bold white narration words with a dark outline appear centrally. Caption words change with the spoken narration.
- Sampled ending: the lighting shifts darker, then the islands return in a wide view and a “SEASON 2” title appears.

These are visual observations from sampled frames, not a complete timing map. When recreating this specific clip, inspect the provided MP4 again for exact cut times, dialogue, card text, object paths, and the ending. Do not infer missing beats from this summary.
