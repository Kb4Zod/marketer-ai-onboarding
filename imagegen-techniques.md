---
title: Imagegen Techniques Reference
purpose: A pull-from library of techniques for creating and manipulating images with an AI image generator
audience: Humans and AI assistants suggesting techniques during an imagegen session
version: 1.0
---

# Imagegen Techniques Reference

A library of discrete, named techniques for generating and editing images with an AI image generator. It is built to be **pulled from**: each entry is self-contained, so an assistant (or you) can lift a single technique and apply it without reading the whole doc.

> **Scope note.** These techniques are tool-agnostic. They describe *what to ask for* and *how to phrase it*, not the exact command syntax of any one imagegen implementation. Where a technique depends on a specific feature (masking, seeds, image input), it says so — confirm your tool supports it before suggesting it.

## How to use this doc

- **Browse by goal.** Sections are grouped by intent: build a prompt, control output, edit an existing image, iterate, stay consistent, troubleshoot.
- **Each technique has the same shape:** what it does → when to suggest it → how to phrase it. That uniformity is deliberate so techniques are easy to extract programmatically.
- **Cheat tables** at the end are the fastest "pull": vocabulary lists for lighting, shot types, styles, and moods that drop straight into a prompt.

---

## 1. Anatomy of a strong prompt

Most image prompts improve when they cover these slots, roughly in this order of importance. You don't need all of them — but naming the gaps tells you what to add.

| Slot | Answers | Example fragment |
|------|---------|------------------|
| **Subject** | What/who is in frame | "a weathered lighthouse keeper" |
| **Subject detail** | Attributes, count, state | "elderly, white beard, oilskin coat" |
| **Action / pose** | What they're doing | "leaning into the wind, holding a lantern" |
| **Setting** | Where, time, weather | "rocky cliff at dusk, storm rolling in" |
| **Composition** | Framing, angle | "low-angle wide shot, rule of thirds" |
| **Style / medium** | The visual language | "oil painting, loose impasto brushwork" |
| **Lighting** | Light source and quality | "warm lantern glow against cold blue sky" |
| **Color / mood** | Palette and feeling | "muted teal and amber, melancholic" |
| **Quality cues** | Render fidelity | "highly detailed, sharp focus" |
| **Aspect ratio** | Shape for the destination | "3:2 landscape" |

**Front-load what matters.** Many models weight earlier tokens more heavily. Put the subject and the single most important descriptor first.

---

## 2. Creation techniques (prompting)

### Specificity over adjectives
- **Does:** Replaces vague mood words with concrete, nameable things the model can render.
- **Suggest when:** Output is generic or "averaged-looking."
- **How:** Trade "beautiful forest" for "a misty old-growth redwood forest, ferns on the floor, shafts of morning light." Concrete nouns beat abstract praise.

### Subject anchoring
- **Does:** Pins down exactly what the image is *about* so it doesn't drift.
- **Suggest when:** The generator keeps inventing or omitting the main subject.
- **How:** State the subject once, clearly, and give it 2–4 defining attributes. Avoid burying it mid-sentence.

### Medium specification
- **Does:** Sets the physical/visual material of the image.
- **Suggest when:** The user hasn't said whether they want a photo, painting, render, etc.
- **How:** Name the medium explicitly — "studio photograph," "watercolor," "3D render, octane," "flat vector illustration," "charcoal sketch," "pixel art," "isometric 3D." The medium changes everything downstream.

### Style specification
- **Does:** Applies a recognizable visual language.
- **Suggest when:** Output is competent but characterless.
- **How:** Reference movements or genres ("art nouveau," "bauhaus poster," "cyberpunk," "1950s sci-fi pulp," "ukiyo-e woodblock"). Prefer movements, eras, and genres over the names of living artists (see §9).

### Camera & lens language (for photoreal)
- **Does:** Drives realism and controls depth/framing the way a photographer would.
- **Suggest when:** The goal is photographic and looks flat or "digital."
- **How:** Specify focal length and aperture: "85mm portrait lens, f/1.4, shallow depth of field, creamy bokeh" or "wide 24mm, deep focus." Add film stock or sensor cues ("shot on 35mm film, slight grain") for texture.

### Lighting design
- **Does:** Lighting is the single biggest lever on mood and quality.
- **Suggest when:** Image looks flat, lifeless, or amateur.
- **How:** Name a setup: "soft diffused window light," "dramatic chiaroscuro," "golden-hour backlight with rim lighting," "neon glow, magenta and cyan," "overcast soft light." See the lighting cheat table in §10.

### Composition & framing
- **Does:** Controls where the eye goes and how the subject sits in frame.
- **Suggest when:** The subject is awkwardly centered or cramped.
- **How:** Use named devices: "rule of thirds," "centered symmetry," "leading lines," "negative space on the left," "Dutch angle," "extreme close-up," "bird's-eye view." See the shot-type table in §10.

### Color palette control
- **Does:** Unifies the image and sets emotional temperature.
- **Suggest when:** Colors clash or feel random.
- **How:** Specify a palette ("muted earth tones," "monochrome blue," "complementary orange and teal," "pastel") or a grading reference ("teal-and-orange color grade," "sepia"). Limiting the palette usually reads as more intentional.

### Mood / atmosphere words
- **Does:** Nudges the overall feeling without over-specifying.
- **Suggest when:** The image is technically fine but emotionally neutral.
- **How:** Add 1–3 mood words: "serene," "ominous," "whimsical," "nostalgic," "epic." Don't pile on — too many dilute each other.

### Detail & texture cues
- **Does:** Pushes fidelity and surface realism.
- **Suggest when:** Surfaces look plastic or under-described.
- **How:** Name materials and finishes: "weathered brass, patina," "rough linen weave," "wet cobblestones," "frosted glass." Quality tags like "highly detailed, intricate" help but mean little on their own — pair them with real materials.

### Aspect ratio matching
- **Does:** Shapes the canvas for its destination.
- **Suggest when:** The user has a target (banner, avatar, print, phone wallpaper).
- **How:** Pick deliberately: 16:9 video/desktop, 9:16 phone/story, 1:1 avatar/icon, 3:2 print photo, 4:5 social portrait, 2:3 poster. Composition advice should follow the chosen ratio.

### Text-in-image discipline
- **Does:** Improves the odds of legible words (a known weak spot).
- **Suggest when:** A sign, label, or logo word must appear.
- **How:** Keep it short, put the exact text in quotes ("a sign reading 'OPEN'"), and expect to regenerate. Long phrases and small text almost always garble. Consider adding the text afterward in an editor for anything critical.

---

## 3. Control techniques

### Negative / exclusion prompting
- **Does:** Tells the generator what to keep out.
- **Suggest when:** A recurring unwanted element won't go away (extra limbs, text, watermarks, blur).
- **How:** If the tool has a negative-prompt field, list exclusions there ("blurry, extra fingers, text, watermark"). If not, phrase positively instead — describe the desired state ("clean background," "hands clearly visible, five fingers") since some models ignore "no X" instructions.

### Emphasis / weighting
- **Does:** Raises or lowers how strongly a term influences the image.
- **Suggest when:** One element is being under- or over-expressed.
- **How:** If the tool supports weight syntax (e.g. `(term:1.3)`), use it. If not, emphasize by position (move it earlier) and by repetition/restatement ("a red door — the red door is the focal point").

### Reference-by-description
- **Does:** Borrows a well-known look the model already understands.
- **Suggest when:** You can name something close to the target.
- **How:** "in the style of a vintage travel poster," "lit like a film noir," "composed like a Renaissance portrait." References are shorthand that compress many tokens into one recognizable target.

### Seed control
- **Does:** Locks the random starting point for reproducibility.
- **Suggest when:** You found a good result and want to vary *one* thing while holding the rest steady.
- **How:** If seeds are exposed, reuse the seed and change a single prompt element. New seed = fresh composition; same seed + tweaked prompt = controlled variation.

### Prompt length discipline
- **Does:** Keeps the signal from getting diluted.
- **Suggest when:** A long prompt is producing muddy, unfocused results.
- **How:** Cut filler and redundant quality tags. A tight 1–3 sentence prompt with strong nouns often beats a 200-word kitchen-sink prompt.

---

## 4. Manipulation & editing techniques

> These require a tool that accepts an input image and/or supports masking. Confirm support before suggesting.

### Image-to-image (img2img)
- **Does:** Uses an existing image as the structural/stylistic basis for a new generation.
- **Suggest when:** The user has a rough sketch, a photo to restyle, or a composition to preserve.
- **How:** Provide the source image plus a prompt, and set a **strength/denoise** value: low strength stays close to the original, high strength reinvents it. Sweep the strength to find the balance.

### Inpainting (masked edit)
- **Does:** Regenerates only a selected region while keeping the rest untouched.
- **Suggest when:** Fixing hands, swapping an object, removing a distraction, changing one element.
- **How:** Mask the region, then prompt for what should fill it ("replace with a wooden chair"). Feather the mask edges to blend. Iterate the mask, not the whole image.

### Outpainting / uncropping
- **Does:** Extends the canvas beyond the original frame.
- **Suggest when:** The user needs more headroom, a wider scene, or a different aspect ratio from an existing image.
- **How:** Expand the canvas in one direction at a time and prompt for what continues there. Smaller expansions blend better than one huge jump.

### Variations
- **Does:** Produces alternatives close to a chosen image.
- **Suggest when:** A result is *almost* right and you want options around it.
- **How:** Generate a batch (4+) from the same prompt/seed family, pick the best, then run variations on that one. Pick-and-evolve beats endless re-rolling from scratch.

### Style transfer
- **Does:** Applies the look of a style/reference to existing content.
- **Suggest when:** The composition is good but the aesthetic needs to change.
- **How:** Feed the content image and describe the target style, or supply a style-reference image if the tool supports dual inputs. Keep content strength high so the subject survives the restyle.

### Object add / remove
- **Does:** Adds or deletes a specific element.
- **Suggest when:** Cleaning up clutter or inserting a needed prop.
- **How:** For removal, mask the object and prompt for the background that belongs there. For addition, mask empty space and prompt the new object with placement and scale cues.

### Background replacement
- **Does:** Swaps the setting behind a subject.
- **Suggest when:** Subject is good, environment is wrong.
- **How:** Mask the subject (or inverse-mask the background) and prompt the new scene. Match the lighting direction in your prompt so the subject doesn't look pasted in.

### Upscale / enhance
- **Does:** Increases resolution and can sharpen detail.
- **Suggest when:** The composition is final but the image is too small or soft for its use.
- **How:** Run an upscale pass last, after all creative edits. Some upscalers hallucinate detail — review faces and text afterward.

### Lighting & color edit
- **Does:** Re-grades an existing image without re-composing it.
- **Suggest when:** Mood is off but content is right.
- **How:** Use low-strength img2img with a prompt describing only the new lighting/color ("warm golden-hour relight," "cooler, desaturated"). Hold structure with low denoise.

---

## 5. Iteration & workflow strategies

### Broad-to-narrow
- **Does:** Finds the right direction before polishing.
- **How:** Start with a loose prompt to see what the model gravitates toward, then progressively add constraints (style, lighting, composition) once the basics land.

### One change per iteration
- **Does:** Makes prompt debugging legible.
- **How:** When chasing a problem, change a single variable at a time. Changing five things means you won't know which one helped.

### Generate-critique-refine loop
- **Does:** Turns vague dissatisfaction into a concrete next prompt.
- **How:** After each batch, name *specifically* what's wrong ("too symmetrical, lighting too flat, wrong era") and translate each into a prompt edit. This is the loop an assistant should run with the user.

### Batch and select
- **Does:** Exploits randomness instead of fighting it.
- **How:** Generate several at once and curate. Cheaper and faster than perfecting a prompt to force a single output.

### Prompt library / templates
- **Does:** Makes good results repeatable.
- **How:** Save prompts that worked, parameterized: `[subject], [style], [lighting], [composition], [aspect ratio]`. Reuse the skeleton and swap the subject.

---

## 6. Consistency across a series

### Locked descriptor block
- **Does:** Keeps a character or product looking the same across images.
- **How:** Write a fixed description block (the same wording every time) for the recurring subject, and only change the scene/action around it.

### Seed reuse
- **Does:** Holds composition steady across variations.
- **How:** Reuse the seed and change only the action or setting. Best for "same character, new pose" within similar framing.

### Character / style sheet
- **Does:** Establishes a reference the model can match against.
- **How:** Generate one strong "hero" image, then use it as an img2img or style reference for the rest of the set so they share a look.

### Consistent style tags
- **Does:** Unifies a set visually even when subjects differ.
- **How:** Append the same style + lighting + palette clause to every prompt in the series.

---

## 7. Common failure modes & fixes

| Symptom | Likely cause | Fix |
|---------|-------------|-----|
| Mangled hands / extra fingers | Hard for most models | Inpaint the hands; or prompt "hands clearly visible, natural anatomy"; crop them out of frame |
| Garbled text | Text rendering is weak | Keep text short and quoted; regenerate; add text in an editor afterward |
| Flat, lifeless image | No lighting direction | Add a named lighting setup (§2) |
| Generic / averaged look | Prompt too vague | Swap adjectives for concrete nouns; add medium + style |
| Subject ignored or duplicated | Subject buried or weakly anchored | Move subject to the front; restate it; reduce competing detail |
| Muddy, unfocused result | Prompt too long | Cut filler and redundant quality tags |
| Unwanted object won't leave | Positive mention or strong prior | Use negative prompt, or inpaint it out |
| Pasted-in / mismatched composite | Lighting mismatch | Specify matching light direction and color temperature for added elements |
| Wrong aspect ratio for use | Default ratio | Set the ratio explicitly before generating, not after |

---

## 8. Suggestion playbook (for AI assisting a user)

When helping someone use imagegen, an assistant can move through this ladder:

1. **Clarify the destination first** — what's the image *for*? That sets aspect ratio and medium.
2. **Fill the anatomy slots** (§1) — name which slots are empty and offer concrete options.
3. **Offer 2–3 style directions** rather than picking one silently.
4. **Generate broad, then narrow** (§5).
5. **Critique specifically** and translate each critique into one prompt edit.
6. **Reach for editing techniques** (§4) once composition is right, instead of re-rolling from scratch.
7. **Lock and reuse** what works (§6) for any series.

---

## 9. Constraints & responsible use

- **Real, identifiable people:** Avoid generating real individuals (especially private people, and depicting public figures in fabricated scenarios). Describe a *type* ("a middle-aged firefighter") instead of a named person.
- **Copyrighted characters & IP:** Don't recreate trademarked characters, logos, or branded media. Build original characters with similar *genre* cues instead.
- **Living artists' styles:** Prefer movements, eras, and genres over "in the style of [living artist]." Named-artist mimicry is contested and often unnecessary — the underlying visual traits can be described directly.
- **Harmful or explicit content:** Out of scope regardless of framing.
- **Disclosure:** AI-generated images intended to inform (news, evidence, documentation) should be labeled as synthetic.

---

## 10. Cheat tables (fastest pull)

### Lighting
`soft diffused light` · `hard direct light` · `golden hour` · `blue hour` · `backlight / rim light` · `chiaroscuro` · `Rembrandt lighting` · `studio softbox` · `neon glow` · `candlelight` · `overcast` · `volumetric / god rays` · `silhouette` · `high-key (bright, low contrast)` · `low-key (dark, high contrast)`

### Shot type & angle
`extreme close-up` · `close-up` · `medium shot` · `full body` · `wide / establishing shot` · `aerial / bird's-eye` · `low angle` · `high angle` · `eye level` · `over-the-shoulder` · `Dutch angle` · `macro` · `panorama`

### Composition devices
`rule of thirds` · `centered symmetry` · `leading lines` · `negative space` · `framing (foreground frame)` · `golden ratio` · `depth layering (fore/mid/background)` · `vanishing point`

### Medium
`studio photograph` · `film photograph` · `oil painting` · `watercolor` · `gouache` · `charcoal sketch` · `ink line art` · `3D render` · `claymation` · `flat vector` · `pixel art` · `isometric` · `low poly` · `papercraft` · `woodblock print`

### Style / genre
`art nouveau` · `bauhaus` · `art deco` · `cyberpunk` · `solarpunk` · `steampunk` · `film noir` · `vaporwave` · `cottagecore` · `brutalist` · `minimalist` · `surrealist` · `1950s pulp` · `vintage travel poster` · `ukiyo-e` · `impressionist`

### Mood
`serene` · `ominous` · `whimsical` · `nostalgic` · `epic` · `melancholic` · `cozy` · `tense` · `dreamlike` · `gritty` · `playful` · `solemn`

### Camera (photoreal)
`24mm wide` · `50mm natural` · `85mm portrait` · `f/1.4 shallow DOF` · `f/8 deep focus` · `bokeh` · `motion blur` · `long exposure` · `tilt-shift` · `shot on 35mm film, grain`

### Aspect ratios by use
`16:9` desktop/video · `9:16` phone/story · `1:1` avatar/icon · `4:5` social portrait · `3:2` print photo · `2:3` poster · `21:9` cinematic banner

---

## 11. Reusable prompt template

```
[Subject + 2-4 defining attributes],
[action/pose], [setting + time + weather],
[medium], [style/genre],
[lighting setup], [color palette + mood],
[composition device], [shot type/angle],
[quality cues]. --ar [aspect ratio]
```

**Worked example:**

```
An elderly lighthouse keeper, white beard, oilskin coat,
leaning into the wind holding a lantern, on a rocky cliff at dusk with a storm rolling in,
oil painting, loose impasto brushwork,
warm lantern glow against a cold blue sky, rim lighting,
muted teal and amber, melancholic,
rule of thirds with negative space, low-angle wide shot,
highly detailed. --ar 3:2
```

Strip slots you don't need; keep the order so the most important tokens stay near the front.
