---
name: handrawn-illustrations
description: Generate hand-drawn article illustrations in the Ink style. Use when the user asks for article images, blog illustrations, Notion docs, workflow docs, methodology diagrams, processes, structures, states, metaphors, or viewpoints — especially requests for "absurd," "Ink," "hand-drawn," "inline illustrations," "article images," "illustration suggestions," "shot lists," or "remove title / edit image." Defaults to the Ink IP, pure white hand-drawn lines, sparse red/orange/blue annotations, and a clean but wildly imaginative visual style.
---

# Handrawn Illustrations (Ink)

## Core Purpose

Design and generate 16:9 horizontal inline illustrations for English articles. The goal is not commercial illustration, PPT infographics, or cute cartoons — it is to turn a key judgment, process, structure, state, or metaphor from the article into a clean, absurd, creative, readable hand-drawn explainer that does not read like a manual.

The default visual IP is **Ink**: a solid-black creature with white dot eyes, thin legs, and a blank expression, earnestly doing something absurd but coherent. Ink must participate in the core action of the image — not stand off to the side as decoration.

## Read These References First

Load as needed; do not dump everything into context at once:

- `references/style-dna.md` — style DNA, color, text, taboos.
- `references/ink-character.md` — Ink IP appearance, personality, action library, taboos.
- `references/composition-patterns.md` — structure types, original metaphor methods, anti-copy rules.
- `references/prompt-template.md` — single-image generation prompt template.
- `references/qa-checklist.md` — post-generation checks and iteration rules.
- `assets/examples/` — low-frequency visual calibration only; not part of the default generation path. Do not copy compositions, objects, or labels from these cases.

## Workflow

### 1. Digest the Article

Read the user's article, link, Notion page, Markdown file, or screenshot. Extract:

- What is the core argument
- Which paragraphs carry cognitive turns
- What content benefits from a visual
- What should stay text-only

Do not illustrate evenly. Prioritize **cognitive anchors**, e.g.: core judgment, two breakpoints, input/output loop, branching, before/after contrast, one-to-many reuse, handoff path, common pitfalls, character state changes.

### 2. Illustration Strategy First

If the user only asks to "analyze where to illustrate / think about illustration points," output a shot list. For each image specify:

- Placement (after which paragraph)
- Theme
- Core meaning
- Structure type
- What Ink is doing
- Suggested elements
- Suggested English label words

Default 4–8 images. Short articles: 1–3; long articles: rarely exceed 9. Enough is enough — avoid turning the article into a picture book.

### 3. Generate One Image at a Time

If the user explicitly asks to "generate / output / make images," do not stop for confirmation; use built-in `image_gen` once per image. Do not combine multiple images into one file.

Each image explains one core structure. The prompt must include:

- 16:9 horizontal article illustration
- Pure white background
- Black hand-drawn line art
- Sparse red/orange/blue handwritten English annotations
- Lots of whitespace
- Ink as the core action subject
- No PPT, commercial illustration, childish cute style, complex architecture, or top-left type titles

Do not replicate the bundled example. It only calibrates line density and how Ink participates — do not reuse the ship-plank replacement composition unless the user explicitly asks to replicate it. Invent a fresh metaphor from the current article every time.

### 4. Check and Iterate

After generation, run `references/qa-checklist.md`. If any of these appear, regenerate or edit locally:

- Ink is only decoration
- Frame is too crowded
- Looks too much like a flowchart/PPT
- Too much text or severe misspellings
- Top-left titles like "Common Pitfalls / Flowchart / System Architecture"
- Style too cute, childish, or stiff
- Background is not clean white

### 5. Save and Deliver

If working in a workspace, copy final images to:

```text
assets/<article-slug>-illustrations/
```

Name in order:

```text
01-topic-name.png
02-topic-name.png
```

Keep original generation files; do not overwrite existing assets unless the user explicitly asks to replace.

## Output Tone

Pre-generation strategy output should be short and precise. Post-generation delivery should include:

- How many images were generated
- Purpose of each image
- Save path
- Which images are most stable vs optional

Do not write long style theory; let the images speak.
