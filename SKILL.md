---
name: motionite
description: Motion design skill for AI agents using Remotion — 15 styles, 70 techniques. Use for motion graphics video creation.
---

# Motionite

## Workflow

1. **Brief first** — subject, audience, duration, aspect ratio, and the one message the video must land.
2. **Moodboard & shot list** — decide ground/colour from the subject; the subject fills the frame. No coding before the look is chosen.
3. **Pick a style** — choose one of the 15 styles and only the techniques that serve the brief.
4. **Build frame-driven** — Remotion/React, animation derived from the current frame.
5. **Still approval** — render representative stills and get approval before the full render.
6. **Render & QA** — extract frames, inspect them, fix issues, re-render. Never deliver an unverified render.

## Motion rules

- No linear interpolation; use easing/spring and clamp `interpolate` ranges.
- Stagger entrances; exits are faster than entrances.
- Keep text readable at final size; check contrast against the ground colour.
- Respect safe areas for the target platform (captions, UI overlays).

## QA checklist

- [ ] First and last frames look intentional (no half-entered elements).
- [ ] No element pops, clips, or overlaps text unintentionally.
- [ ] Timing matches the brief's duration and pacing.
- [ ] Export settings match the destination platform.
