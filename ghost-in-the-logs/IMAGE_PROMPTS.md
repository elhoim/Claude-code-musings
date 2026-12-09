# GHOST IN THE LOGS — Image prompt pack

Generate these with any image model (Midjourney, Flux, GPT-Image, Imagen, SDXL and so on). Drop the results into `assets/images/` using the **exact filenames** below, then tell me. I will wire them into the scenes, cut out the characters locally and animate them (parallax, camera moves, glitch, HUD overlays and type are all done in code).

## Ground rules
1. **Do the three character sheets first** (C1, C2, C3). Then feed each sheet back to the model as a **reference image** for every later shot of that character. This is what keeps Rin and SIGMA looking like the same people.
2. **Never put text in an image.** All type, HUD, logs and numbers are added in code. The prompts say "no text"; if the model adds it anyway, regenerate.
3. **Aspect and size:** backgrounds are **16:9, at least 1920×1080** (2560×1440 or larger is better, since I need room to push in). Characters can be any ratio but keep the whole figure in frame with margin.
4. **Characters: plain flat background.** Every character image uses a flat, even light-grey `#D9D9D9` background with no shadow, floor or gradient, so I can cut them out cleanly with a local background remover.
5. **Backgrounds: no characters.** Leave deliberate empty space where noted, because that's where I place the characters and HUD.
6. **PNG or high-quality JPG.** Don't upscale with heavy smoothing (it destroys ink lines).

## Style anchor
**Paste this at the start of every prompt.** Keep it identical.

```
STYLE: late-1990s / early-2000s cyberpunk anime cel animation, hand-inked hard black outlines, flat cel shading with two-tone shadows, painted background art, subtle film grain, slight halation glow on neon lights only, cinematic widescreen. Palette limited to: deep void navy #070B1A, neon magenta #FF2E88, electric cyan #19E3FF, with acid yellow #F5FF3D used ONLY for a single tiny anomaly accent. Warning red #FF3B3B used ONLY for the antagonist. No text, no letters, no logos, no watermark, no UI.
```

**Negative prompt** (for models that support one):
```
text, letters, captions, watermark, logo, signature, 3D render, photorealistic, glossy plastic skin, western comic style, chibi, extra fingers, deformed hands, blurry, low contrast, muddy colors, cluttered white background
```

---

## 1. Character sheets (generate first, use as references)

### `C1-rin-sheet.png` — Rin Kazama, turnaround
Aspect 16:9, flat `#D9D9D9` background.
```
[STYLE]. Character design reference sheet, flat light-grey #D9D9D9 background, no shadows. RIN KAZAMA, a calm, curious female threat hunter in her mid-20s. Silver asymmetrical bob haircut, sharp bangs. LEFT eye is cybernetic with a glowing electric-cyan iris ring and thin circuit lines at the temple; right eye is natural dark brown. Oversized black techwear jacket with magenta piping and a rectangular patch on the left sleeve (blank, no text), fingerless gloves, slim cargo pants, chunky boots, small hip-mounted data deck. Relaxed, observant posture. Show four views in one row: front, three-quarter, side, back. Below them: four head close-ups with expressions — neutral, curious, focused, small smirk. Clean consistent proportions across all views.
```

### `C2-sigma-sheet.png` — SIGMA, the AI fox-spirit
```
[STYLE]. Character design reference sheet, flat light-grey #D9D9D9 background. SIGMA, a floating holographic fox spirit whose body is made entirely of scrolling lines of cyan and magenta code (abstract glyph streams, NOT readable text), semi-transparent, with a bright cyan core in the chest and two bushy tails that trail off into streams of data. Large expressive ears, narrow amused eyes, dry and wry expression. Show: front view, side view, a curled-up resting pose, an alert pose with ears perked and eyes wide, and a smug smirk close-up. Hard ink outlines even on the holographic body.
```

### `C3-ghost-sheet.png` — The Ghost, adversary
```
[STYLE]. Character design reference sheet, flat light-grey #D9D9D9 background. THE GHOST, a hostile intruder who is never seen clearly: a tall humanoid silhouette made of warning-red #FF3B3B glitching pixel blocks and torn scanline fragments, slightly hunched, long coat that dissolves into drifting pixel debris, face a smooth blank mask with two thin glowing red slit eyes. Show: full-body standing silhouette, a mid-glitch pose with the body split into offset horizontal slices, a closeup of the red eyes, and a back-turned walking pose. Menacing but elegant. Use red only; no other accent colours.
```

---

## 2. Character shots (use the sheets as reference images)

All on flat `#D9D9D9`, full body in frame, generous margin. Add to every prompt: *"Use the attached character sheet as reference; match face, hair, outfit and proportions exactly."*

| File | Prompt (after `[STYLE]`) |
|---|---|
| `R1-rin-rooftop.png` | Rin seen from behind and slightly to the side, standing relaxed, holding a paper noodle cup with chopsticks, looking out over an unseen city, jacket sleeves loose. Head slightly turned so the cyan cybernetic eye catches light. Calm mood. |
| `R2-rin-hunt-den.png` | Rin standing, front three-quarter view, both arms raised in a sweeping "swipe through floating screens" gesture, intense focused expression, cyan eye ring bright. |
| `R3-rin-diving.png` | Rin falling headfirst through the air, body stretched along a diagonal, jacket billowing, arms trailing behind, cyan eye blazing, fearless grin. Dynamic anime foreshortening. |
| `R4-rin-action.png` | Rin in a decisive action pose, one hand thrust forward fingers spread as if casting a command, the other hand pulled back, hair whipping, determined expression. Low camera angle. |
| `R5-rin-closeup.png` | Chest-up portrait, Rin smirking, looking just past the camera, one eyebrow raised, cyan eye glowing. Soft light from the left in magenta. |
| `R6-rin-eye-macro.png` | Extreme close-up of Rin's cybernetic left eye filling the frame, cyan iris ring with fine circuit-like segments, a tiny yellow reflection spot in the pupil, long lashes, skin tone sliver around. (This one can use a **dark navy `#070B1A`** background instead of grey.) |
| `S1-sigma-neutral.png` | SIGMA floating in a gentle curve, body made of flowing data streams, tails trailing, looking forward with a wry expression. |
| `S2-sigma-alert.png` | SIGMA with ears perked straight up, eyes wide, body flaring brighter, one paw raised as if pointing. |
| `G1-ghost-silhouette.png` | The Ghost standing full-body, facing the camera, red glitch silhouette, slices offset horizontally, pixel debris drifting off the coat. |
| `G2-ghost-eyes.png` | Extreme close-up of the Ghost's two thin red slit eyes in a dark glitching mask, scanline tears across the image. **Dark navy `#070B1A` background.** |

---

## 3. Backgrounds (no characters, 16:9, minimum 1920×1080)

Painted-background look: more detailed than the characters, softer edges, atmospheric depth.

### `B1-arcology-night.png` — cold open
```
[STYLE]. Wide establishing shot of MERIDIAN ARCOLOGY at night in heavy rain, a gigantic vertical megacity of stacked terraced districts, layered towers, hovering traffic lanes, huge glowing billboards (abstract shapes and blank glowing panels only, no text). A calm rooftop foreground at the lower left with a low railing and puddles reflecting cyan and magenta neon. One very large blank rectangular holographic panel in the upper-middle sky, glowing soft cyan, reserved for a dashboard I will add later. Depth layers clearly separated: foreground rooftop, mid towers, far glowing skyline. Mostly cool navy and cyan, magenta in accents. Moody, quiet, expectant.
```

### `B2-arcology-dawn.png` — ending
Same composition as B1, **same camera, same layout** (attach B1 as a reference):
```
[STYLE]. The exact same view as the reference image (same buildings, same rooftop foreground, same blank holographic panel) but at sunrise after the rain: warm peach-and-magenta light on the horizon, wet surfaces glittering, softer clouds, neon lights fading. Hopeful, calm. A tiny single acid-yellow flicker in the far distance on one tower.
```

### `B3-hunt-den.png` — Hunt Den interior
```
[STYLE]. Interior of a cramped neon-lit hacker's workroom, no people. Curved wall of mismatched floating holographic screens showing abstract glowing charts and glyph streams (no readable text), cables, a reclined chair, a low table with a half-empty noodle bowl, rain on a window at the far left showing the megacity glow. Left third of the frame deliberately clear and uncluttered for a character. Navy shadows, cyan screen light, magenta accent lamp.
```

### `B4-market-level.png` — endpoints bazaar
```
[STYLE]. A dense neon night bazaar in a multi-level megacity district, narrow aisle seen in one-point perspective, hundreds of tiny stalls with glowing signs (abstract shapes, no text), crowds of anonymous silhouetted shoppers in cyan light, hanging cables and lanterns, steam. Each stall has a small glowing terminal. Cyan dominant, magenta lantern accents. Centre aisle clear and leading to a bright vanishing point.
```

### `B5-undercity.png` — server undercity
```
[STYLE]. A vast underground machine district, towering server racks like skyscrapers receding into darkness, narrow elevated walkways and rails, thick cable bundles, blinking tiny status lights, low fog at the floor, shafts of cyan light from above. One-point perspective with a rail track leading toward a distant glowing vault tower. Dark navy, cyan and a little magenta.
```

### `B6-core-spire-vault.png` — crown jewels
```
[STYLE]. A monumental circular vault door, tall as a building, set into the base of a gleaming black spire, thick concentric rings and locking bolts, faint cyan light leaking from the seams, polished floor reflecting it, symmetrical composition, no people. The door is slightly ajar in this version, about one hand-width, with a thin line of light. Ominous and clean.
```

### `B7-data-tunnel.png` — the dive
```
[STYLE]. Looking straight down a tunnel of flowing data streams, vertical ribbons and floating translucent panels of abstract glyphs rushing past, radial perspective converging at a bright cyan point far below, magenta streaks at the edges, motion lines, a strong sense of falling. No text.
```

---

## 4. Optional extras (nice to have)
| File | Prompt (after `[STYLE]`) |
|---|---|
| `X1-corkboard.png` | Close, flat-on view of a detective corkboard in a neon-lit room, pinned blank cards, strings in magenta and cyan, no text, empty centre space. |
| `X2-turnstile-sentry.png` | A small round robotic sentry on a gate turnstile, friendly, one cyan lens eye, holding a stamp, flat `#D9D9D9` background. |
| `X3-vault-closed.png` | Same as B6 but with the vault door **fully closed** and a red-tinted shadow of the intruder's reach just short of it. |

---

## Delivery checklist
```
assets/images/
  C1-rin-sheet.png   C2-sigma-sheet.png   C3-ghost-sheet.png
  R1..R6   S1 S2   G1 G2
  B1..B7
  (optional) X1 X2 X3
```
You don't need to be exact about the extras. If a shot comes out poorly, send what you have and I'll re-crop, re-time or adapt the scene around it. Also tell me if you have **any music or voice recordings** you want to use; otherwise I'll generate the voiceover locally with Kokoro and leave the film silent for music.

## Which image feeds which scene
| Scene | Images |
|---|---|
| Cold open | B1, R1, R6 |
| 1 Assume Breach | B3, R2, S1 |
| 2 Hypothesis | B3, X1, R2, S1 |
| 3 Market Level | B7, R3, B4, S1 |
| 4 Long Tail | B4, R2, S2, G2 (brief) |
| 5 Pivot | B5, B6, G1, R4 |
| 6 Contain | B6, R4, S1/S2, G1 |
| 7 Close the Loop | B3, X2, R2 |
| 8 Quiet After | B2, R1, R5, S2 |
