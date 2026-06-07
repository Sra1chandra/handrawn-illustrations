# Handrawn Illustrations

> Turn judgments, processes, states, and metaphors from English articles into white-background, hand-drawn, absurd-but-clean inline illustrations.
>
> 16:9 landscape | Ink IP | pure white hand-drawn | sparse red/orange/blue annotations | Codex Skill

---

## What This Repo Is

Handrawn Illustrations is a Codex Skill that guides AI agents to generate inline illustrations for articles, posts, blogs, Notion docs, and methodology content.

It is not a generic illustration prompt pack or a PPT infographic template. The core job: understand the article's cognitive anchors, then turn one judgment, process, structure, state, or metaphor into a memorable 16:9 hand-drawn explainer.

The default visual IP is **Ink** — a solid-black creature with white dot eyes, thin legs, and a blank expression. Ink is not a mascot, sticker, or corner decoration; Ink is an absurd worker earnestly running part of the system.

In short: **don't just "add an image" — draw the key cognitive move from the article.**

---

## Who It's For

Good fit:

- Writing English articles that need inline illustrations
- Knowledge content, methodology, AI workflow writing
- Turning abstract judgments into concrete metaphors
- A style lighter and weirder than PPT infographics, with a personal visual signature
- Codex content production with a stable visual language

Not a fit:

- Commercial illustration, brand KV, or polished flat art
- Traditional PPT infographics, complex architecture, or formal flowcharts
- Children's cartoon, cute IP, or sticker/emoji style
- Cramming long copy or full course pages into one image
- Strictly editable vector source files

---

## What It Produces

Default output:

- 16:9 horizontal inline illustrations
- A shot list of 4–8 images per article
- Per image: theme, core meaning, structure type, Ink's action, suggested English labels
- Final PNGs saved to `assets/<article-slug>-illustrations/` in the workspace

Not produced by default:

- PPTX / PDF / Keynote
- SVG / HTML / Canvas editable art
- Commercial posters or cover KV
- Text-heavy infographics

---

## Visual Style

Default "Ink absurd inline illustration" style:

- Pure white background — no paper grain, beige, shadows, or gradients
- Black hand-drawn lines — thin, slight wobble
- Lots of whitespace — subject ~40%–60% of frame
- Sparse red, orange, blue handwritten English annotations
- One core action, structure, state, or metaphor per image
- Ink must participate in the core action — not decorate
- Absurd, creative, clean — not childish or cute

---

## Example Output

### Ship of Theseus

![Ship of Theseus](examples/images/01-ship-of-theseus.png)

Style calibration sample only — not a composition template. Invent fresh metaphors from each article; do not copy this layout unless asked.

---

## Install

Clone the repo:

```bash
git clone <your-repo-url> handrawn-illustrations
cd handrawn-illustrations
```

Copy the skill into your Codex skills directory:

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R ./handrawn-illustrations "${CODEX_HOME:-$HOME/.codex}/skills/"
```

For Cursor, copy to your skills folder instead:

```bash
mkdir -p ~/.cursor/skills
cp -R ./handrawn-illustrations ~/.cursor/skills/
```

Then in Codex:

```text
Use $handrawn-illustrations to design and generate 5 Ink-style hand-drawn inline illustrations for this article.
```

---

## Usage

### Illustration planning only

```text
Use $handrawn-illustrations — do not generate images yet.
Analyze where this article deserves illustrations and output a shot list of ~5 images.
For each: placement, theme, core meaning, structure type, what Ink is doing, suggested English labels.

<paste article>
```

### Generate inline illustrations

```text
Use $handrawn-illustrations to generate 4 Ink-style inline illustrations for this article.
Requirements: 16:9 landscape, pure white background, black hand-drawn lines, sparse red/orange/blue English handwritten labels.

<paste article>
```

### Single concept, one image

```text
Use $handrawn-illustrations to illustrate: "Trust isn't shouted — it's laid brick by brick with evidence."
Absurd but clean; Ink must perform the core action.
```

### Remove title or fix text in an image

```text
Use $handrawn-illustrations to edit this image — remove the "Flowchart" title in the top-left; keep everything else.
```

More examples: [examples/prompts.md](examples/prompts.md).

---

## Workflow

1. Read article, Markdown, Notion content, screenshots, or a user theme
2. Extract core argument, cognitive turns, process structure, visualizable paragraphs
3. Output shot list first — one cognitive anchor per image
4. Pick structure type: Workflow, system slice, before/after, character state, concept metaphor, method layers, map path, or mini comic
5. Invent a low-tech, absurd but coherent physical metaphor
6. Put Ink in the core action
7. Call the image model once per image
8. QA: white background, whitespace, Ink's action, English labels, no PPT feel, no old-case copy
9. Save PNGs and report paths

---

## Directory Layout

```text
.
├── README.md
├── LICENSE
├── NOTICE.md
├── examples/
│   ├── images/
│   │   └── 01-ship-of-theseus.png
│   └── prompts.md
└── handrawn-illustrations/
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    ├── assets/
    │   └── examples/
    └── references/
        ├── style-dna.md
        ├── ink-character.md
        ├── composition-patterns.md
        ├── prompt-template.md
        └── qa-checklist.md
```

Install this subfolder into Codex/Cursor skills:

```text
handrawn-illustrations/
```

Root README, LICENSE, NOTICE, and `examples/` are repo documentation.

---

## Notes

- Shorter English labels in images are more stable.
- One core structure per image — don't turn the article into a manual.
- Ink must drive the action; if the image works without Ink, Ink is too decorative.
- Example images calibrate line density, whitespace, color restraint, and Ink's role — don't copy compositions.
- Image models may hallucinate text, drift style, or add stray titles — check output.
- If labels are badly misspelled, reduce label count and regenerate.

---

## Attribution

Derived from [Ian Xiaohei Illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations) by Ian. See [NOTICE.md](NOTICE.md).

---

## License

MIT License. See [LICENSE](LICENSE).
