---
name: recreate-video-reference
description: Recreate, animate, or edit a video to closely match an attached source clip, including its exact scene order, framing, camera motion, timing, captions, transitions, sound, and visual style. Use when a user asks for the same video, an exact copy, a remake, or matching animation from a video reference.
---

# Recreate a Video Reference

Use the source clip as the authority for every visible and audible detail. First determine whether the user wants a byte-for-byte copy, an edit of the original, or a faithful remake. Read [the workflow guide](references/recreation-workflow.md) before production.

## Workflow

1. **Resolve the meaning of “same.”** If the user wants the identical file, provide or copy the original without re-encoding. If they want changes, preserve the original and make only those edits. For a remake, continue with the reference analysis below.
2. **Inspect the full reference.** Record duration, dimensions, orientation, frame rate, audio tracks, and scene boundaries. Sample frames throughout, then inspect each scene closely enough to map camera movement, object movement, on-screen text, overlays, and transitions. Transcribe speech and note music and sound effects.
3. **Create a shot-by-shot plan.** Give every shot a start and end time, composition, lens or camera angle, subject positions, movement, lighting, text, audio cue, and transition. Describe motion as actions and timing, not just a style adjective. Keep a continuity sheet for recurring characters, props, colors, and locations.
4. **Choose the most faithful production path.** Reuse original footage, images, models, fonts, audio, and overlays when the user has provided them and the requested edit permits it. For new animation, use the available video or 3D tools and build each shot from the plan. Use the same voice track and music when supplied. Do not replace detailed choreography with a single broad text-to-video prompt.
5. **Match technical output settings.** Preserve the source aspect ratio, frame rate, duration, and resolution unless the user asks otherwise. Keep caption wording, spelling, line breaks, font weight, outline, placement, and timing consistent with the reference.
6. **Review against the reference.** Compare a contact sheet at matching timestamps, inspect scene transitions and motion, check audio synchronization, and confirm the final duration and dimensions. Correct the largest differences first, then review again.
7. **Be precise about fidelity.** A generated remake cannot be guaranteed pixel-identical to its source. Say so briefly when relevant, and distinguish a faithful recreation from an exact copy. Never describe a storyboard, prompt, or partial render as a finished video.

## Output

Deliver the rendered video when the available tools can produce it. If they cannot, state that clearly and provide the most useful production-ready deliverable available, such as the timed shot plan, caption transcript, asset list, or editor instructions. Do not ask the user to repeat details visible in the reference; ask only for a decision that blocks production.
