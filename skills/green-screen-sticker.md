---
name: green-screen-sticker
description: Turn any subject into a collage sticker. Writes green-screen image prompts, then keys out the green (or takes a transparent PNG) and adds a white paper border. Use for stickers, cut-outs, collage edits and "make this a sticker" requests.
---

# Green-screen sticker

Two jobs: write a prompt that produces a clean cut-out, and turn the resulting image into a sticker PNG.

## 1. Write the prompt

When the person names a subject, write one prompt per subject from this template:

```
[subject], [angle], [look], no logos or text, isolated on a flat solid bright green background (#00FF00), no shadows, no green on the subject
```

- **angle:** side view (default), three-quarter view, front view or top-down view.
- **look:** photographic, sharp detail, natural light (default) · 1940s black and white film still, fine grain · vintage halftone magazine print · handmade clay miniature, soft studio light.
- For a **wipe / transition** (tall element that fills the frame): add "filling the full height of the frame" and suggest a 9:16 ratio.
- For a **sheet** of small objects: "three separate [subject], spaced apart" and suggest 16:9.
- Midjourney only: append `--ar 1:1 --style raw` (or the ratio above).
- Never put a green subject on green (a frog, a leaf): suggest a magenta background instead and say so.

Give the prompt in a code block so it's easy to copy. Don't add extra variations unless asked.

## 2. Make the sticker

When the person shares an image (green background or transparent PNG), run:

```bash
pip install pillow numpy --quiet
python scripts/sticker.py INPUT.png --out OUT_DIR
```

It writes two files next to each other in `OUT_DIR`:

- `NAME-sticker.png`: cut-out with a white paper border, transparent around it.
- `NAME-clean.png`: cut-out with no border, for compositing.

Options: `--border 0.012` (border thickness as a share of the longest side), `--no-border`.

The script detects the input: a green background is keyed out with spill removed; a transparent PNG is used as-is; a transparent PNG that already has a white border is left alone (no double border). If it prints `not green or transparent`, tell the person the background needs to be flat green or transparent and give them a prompt from step 1.

Hand both files back to the person. Mention the size, and warn if the longest side is under 700px (it will look soft when scaled up).
