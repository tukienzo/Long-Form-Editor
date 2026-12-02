# Starter: the fallback style that comes with the pack

**Use it only until you've built your own style** (`prompts/BUILD-MY-STYLE.md`): your edits should look
like you, and building a style takes 20–40 minutes from one reference. The starter is for when you
don't have a reference yet.

**The feel:** bold, modern, energetic and neutral. Big confident type on full-bleed colour fields
(electric cobalt and deep ink), captions that pop word by word, and constant gentle motion. Every
graphic fills the frame and reads in one glance on a phone. It never looks unfinished: no small cards
floating in empty space.

Exact numbers are in `theme.json`. This file says how to use them.

## Palette

| Role | Colour | Use |
|---|---|---|
| cobalt | `#2647FF` → `#1B33CC` (diagonal gradient) | the main colour field: stats, titles, the active row/step, the caption highlight |
| ink | `#0D1020` → `#161B33` (diagonal gradient) | the second colour field: statements, lists, steps, comparisons |
| white | `#FFFFFF` | all main text |
| sky | `#9FB4FF` | secondary text and labels on ink; the "before" side of a comparison |
| cyan | `#35D7FF` | ONLY for ✓ marks, positive numbers ("+40%") and the caption colour of numbers and names; never for text blocks |
| rose | `#FF4D6D` | ONLY for ✕ marks and negative numbers; never for text blocks |

Graphics alternate between cobalt and ink fields so back-to-back graphics never look the same. Text on
cobalt is always white. One highlighted phrase per graphic at most.

## Type

- **Plus Jakarta Sans** (free, Google Fonts) only. Headings and numbers ExtraBold 800, tight letter
  spacing (−3%). Body Bold 700. Labels SemiBold 600 uppercase, +12% letter spacing.
- Sentence case for headings ("Why most people quit"). Labels uppercase.
- **Phone-first sizes:** nothing on a full-screen graphic is smaller than 52 px (labels 40 px). Headings
  120–160 px, statements 140 px, stat numbers 440 px. Two lines maximum for any heading; at most ~8
  words on screen at once (lists excepted, where each row is ≤ 5 words).

## Layout: fill the frame

- 1920×1080, safe margins 120 px left/right, 100 px top/bottom.
- **Every full-screen graphic's content block spans at least 75% of the safe width or 60% of the safe
  height**, vertically centred. **This rule beats every pixel size below:** the sizes are starting
  points for a typical amount of text; with less text (a 3-row list, a 2-line compare), scale the whole
  block up until it fills the frame. Never leave empty space.
- Text is left-aligned on ink fields, centred on cobalt fields (stats, titles, statements on cobalt).
- **The highlight box:** a key word or number sits on a rounded rectangle (radius 18, padding 8×22 px)
  in cobalt (on ink fields) or white with cobalt text (on cobalt fields). It's the style's signature.
- **Field texture:** each field is a soft diagonal gradient (the two colours above) with a large, very
  faint circle (white 4% opacity, 1400 px) off the top-right corner that drifts slowly. No grid, no
  noise, no glow.

## Motion: always alive

- **Wipe in:** a full-screen graphic enters with its colour field wiping across from the right in
  8 frames (easing out, a hard leading edge), and the content following 4 frames behind. The cut from
  the face lands on frame 1 of the wipe, so frame 1 already shows a third of the field (never an empty
  frame). Exits are hard cuts. The content lag never makes a reveal late: an element that belongs to a
  word is timed on its word, and the wipe starts earlier if needed.
- **Graphic straight after graphic:** the new field wipes over the previous graphic (not over the
  face), so the face never flashes between them. A `split` that follows a graphic starts with the face
  card already in place.
- **No empty field:** within 6 frames of the cut-in there is always content on screen (a heading, the
  number, the first row). If the first item's word comes later, the graphic opens with its heading.
- **Elements** pop in: scale 0.85 → 1.00 with a small overshoot (to 1.03) over 9 frames, plus a fade
  over the first 4 frames. Several elements: 5 frames apart.
- **Drift:** every full-screen graphic slowly scales 1.00 → 1.04 over its whole duration. Nothing is
  ever perfectly still.
- **Counters:** numbers ≥ 10 count up over 18 frames (easing out) and land on their word.
- **Highlight box** slides in behind its word from the left in 6 frames when the word is said.
- Everything appears on its word (or up to 0.25 s before) per `guides/editing-rules.md`.

## Captions (every face shot): real energy

- Plus Jakarta Sans 800, 76 px, white, sentence case, centred at 80% of the height, one line of 2–4
  words (max ~22 characters). Words are spaced 0.45 em apart, so the active-word box never touches its
  neighbours.
- **Word by word:** each word pops in on its own start time (scale 0.8 → 1.0 with a small overshoot,
  5 frames). The word being spoken sits on a cobalt highlight box; it moves to the next word as it's
  said. Earlier words in the chunk stay white with no box.
- Numbers and names: shown in cyan text when they're not the active word (`highlight.what`).
- Readability: a tight dark outline (3 px, ink at 85%) plus a soft shadow on every word. On a light or
  busy background (the stage 4 test), add the fallback: an ink box at 70% behind the chunk, growing
  word by word with the words that are visible.
- No captions on full-screen graphics.

## Push-ins and punch-ins (face shots)

- Every face line longer than ~1.2 s gets a smooth push-in (1.00 → 1.06 / 1.09 / 1.12 rotating, never
  the same twice in a row), centred on the measured face.
- **Punch-ins:** on the one strongest word of a punchline, a number said on camera or a direct question,
  cut instantly up by +0.06–0.08, then the slow push continues from there to the end of the line (it
  never freezes). The push-in level for a line with a punch-in is chosen so that start + push + punch
  stays under the camera's maximum (on a 720p camera: e.g. 1.00 → 1.04, punch to 1.10, end at 1.12).
  At most one per face line, and at most one every ~8 s.
- At a rough-cut join between two face shots, the size changes (hides the jump cut).
- Never above the camera's maximum (1.15 for a 1080p camera, 1.12 for 720p).

## Graphic types

### `title`: chapter opener (cobalt field)
A giant chapter number ("02", 520 px, white at 15% opacity) bottom-right, the label "PART 2" (40 px,
uppercase, white) and the title (160 px, 800, white, max 2 lines) centred-left. Holds ~1.5–2.5 s.
Only at chapter starts (and not in videos under ~90 s).

### `statement`: one key sentence (ink field)
The line, shortened to ≤ 8 words, 140 px, 800, white, left-aligned, spanning the width. One word or
short phrase on the cobalt highlight box, which slides in on its word.

### `stat`: one number (cobalt field)
The number huge (440 px, 800, tabular, white) centred, its unit beside it on the baseline (140 px),
a one-line label under it (64 px, white at 85%). Positive/negative changes may use cyan/rose. Numbers
of 10+ count up and land on their word; small numbers appear whole on their word. A thin white line
(8 px) grows under the number as it counts.

### `list`: 2–5 items (ink field)
A heading (110 px) at the top-left, then rows 1500 px wide, each a rounded bar (radius 18, 96 px tall,
`#1F2647`) with a cobalt number chip ("1", 64 px square) and the item (64 px, 700). **One persistent
graphic:** rows pop in as each item is spoken; rows not yet spoken aren't shown, but the block's layout
is fixed from the start (no jumping). The current row turns cobalt; earlier rows go back to the bar
colour.

### `steps`: a process (ink field)
2–4 big tiles spread across the full safe width (equal widths, 340 px tall, radius 18, 28 px apart),
joined by a progress bar that fills cobalt from tile to tile. Each tile: "STEP 1" label (40 px) and a
2–3 word name (64 px, 800, max 2 lines: shorten the name rather than wrap to 3). Tiles pop in on their
words; the active tile is cobalt, done tiles keep a cobalt top edge. A short heading (100 px) sits
above whenever the first tile's word comes later than the cut-in (the no-empty-field rule).

### `compare`: before vs after, A vs B (split field)
The screen splits vertically: left half ink (the old/bad side), right half cobalt (the new/good side),
the split line wiping in. Each side: a label (48 px uppercase) and 1–3 lines (starting at 96 px, 800,
scaled so each side's text spans ~75% of its half). Rose ✕ on the left, cyan ✓ on the right (drawn
shapes, ~120 px). Left side first, right side on its word.

### `quote`: something someone said or wrote (ink field)
A giant cobalt quote mark (300 px) top-left, the quote (88 px, 700, white, max 3 lines), the source
(48 px, sky). Real quotes only.

### `image`: a real screenshot, photo or clip (ink field)
The asset as large as fits inside the margins, radius 18, a 6 px cobalt border, tilted 0° (never
rotated), with the drift. Optional label in a cobalt highlight box overlapping its top-left corner.
Only real assets the person supplied; blur other people's private details.

### `split`: face + points (not full screen)
The camera shrinks into a rounded card (radius 24) on the left 52% of the screen while a cobalt field
wipes in on the right; the right side shows a heading (104 px) and 1–3 points (72 px) that pop in on
their words, filling the panel's height. The face keeps talking with captions off (the points carry the words). Hold 3–8 s.

### `lowerthird`: name or link tag over the face
A cobalt highlight box bottom-left with the name (60 px, 800, white) and, under it, a smaller ink box
with the role or link (40 px). Slides in from the left in 8 frames, holds 3–4 s, cuts out. Once for the
speaker's name early on, and for a link to remember.

## Density

- Graphics cover about **35–50% of the runtime**; the rest is the face with word-by-word captions,
  push-ins and punch-ins.
- The hook (first ~30 s, or the first ~5% of a short video) is the densest: 3–5 graphics.
- After that, one graphic every ~10–20 s; never more than ~20 s of face time without a graphic or a
  `split`.

## Sound

- Sound effects are **medium-low**: a short soft whoosh on every full-screen wipe-in, a light pop (a
  short, soft, rounded click, synthesised if no library sound fits) when each list row / step tile appears, a tick when a stat lands, a riser + soft hit into each chapter.
  All 10–17 dB under the voice.
- Music mood: upbeat, modern, light electronic or pop instrumental with a clear beat. About 15 dB under
  the voice, everywhere except the last line.
