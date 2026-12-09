# Hi, I'm ma mawei 👋

Independent creator prototyping an **AI video storyboard workflow** — turning structured, shot-by-shot storyboards into consistent generated video.

## What I'm building

A repeatable way to direct AI video generation like a film shoot, instead of one-off prompts. Each storyboard locks down, before generation:

- **Shot timeline** — what happens in each second, not just the overall scene
- **Camera** — position, movement, and what stays fixed relative to the subject
- **Visual consistency** — subject design, palette, and lighting held constant across the whole clip
- **Motion limits** — what must not deform, flicker, or cut
- **Sound design** — an audio arc that follows the action, beat by beat
- **Prohibited elements** — no text, watermarks, logos, or unplanned cuts

## Example: warp-to-hard-stop sequence (12s, one continuous shot)

| Time | Beat |
|---|---|
| 0–2.5s | Ship pulls away from a gas giant; its ring narrows to a gold thread |
| 2.5–5s | Engines overload white-hot; background stars stretch into streaks |
| 5–8s | Warp field forms; space compresses ahead of the ship |
| 8–10s | White light swallows the frame; sound rises to a tinnitus-like pitch |
| 10–12s | Hard stop — absolute stillness, suspended particles, one metallic echo |

The same method drives short character-driven clips from reference images: locked framing (e.g. 9:16), a single handheld take, and a clear setup → action → closing frame.

## What I'm testing next

- Consistency of subject, palette, and camera across longer multi-beat sequences
- Motion control: acceleration, warp, and hard stops without deformation or flicker
- End-to-end generation via API (text, image, and video models) driven by structured storyboard specs
- Feedback loops on where model output drifts from the storyboard, and how prompt structure fixes it

## Find me

- X: [@ma_mawei71831](https://x.com/ma_mawei71831)
