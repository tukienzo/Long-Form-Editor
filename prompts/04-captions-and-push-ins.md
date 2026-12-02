# Stage 4: Captions and face push-ins

**What it does:** sets up the video project (Remotion, a free tool that turns code into video) and
builds the "face layer": your cut video, with your words as captions in your style, and smooth
push-ins toward your face on your face lines.
**Time:** 5–15 minutes the first time (installing Remotion), a few minutes after that.
**You get:** a short preview clip and a few still frames to look at.

## Paste this

```
Build the captions and face push-ins for my video. Read prompts/04-captions-and-push-ins.md and follow it.
```

---

## Instructions for Claude

Read `guides/editing-rules.md` §4–§5, the active style (`STYLE.md`, `theme.json`), `plan.json`,
`faces.json` and `words_cut.json`.

### A. The Remotion project (`projects/<video>/04-build/`)
1. If `tools/remotion-template/` exists (from an earlier video), copy it. Otherwise create a minimal
   Remotion project and, once it renders, save a clean copy as `tools/remotion-template/` (without
   `node_modules`, `public/` media or `out/`) for next time:
   - `package.json` with `remotion`, `@remotion/cli`, `@remotion/google-fonts`,
     `@remotion/layout-utils` (all Remotion 4.x at the **exact same version**: check the latest with
     `npm view remotion version`), `react` and `react-dom` 19, TypeScript; a `remotion.config.ts`;
     `src/index.ts` registering a `Root` with one composition `Main` (1920×1080, 30 fps,
     `durationInFrames` = the plan's `duration_f`).
   - `npm install` (takes a few minutes the first time).
   - Then, **in the background**, run `npx remotion browser ensure`: Remotion downloads its own
     headless browser (~100+ MB) the first time, with no progress shown. Tell the person ("downloading
     the renderer, a few minutes, once") so it doesn't look frozen.
   - Windows: when calling npx from Python, use `npx.cmd`.
   - Remotion's license is free for individuals and small companies (up to 3 people); say so in the
     report in one line.
2. Copy `02-rough-cut/cut.mp4` into `public/cut.mp4`. Copy `plan.json`, `faces.json`,
   `words_cut.json` and the style's `theme.json` into `src/data/` (copies, re-copied whenever the
   originals change).
3. Load fonts from `theme.json` (`@remotion/google-fonts/<Family>` for Google fonts; for a local font
   file, put it in `public/fonts/` and load it with the browser's `FontFace` + `delayRender`). Fonts
   must be loaded before the first frame renders.

### B. The face layer
4. `Main` renders, for every frame, the cut video full screen with `<OffthreadVideo src={staticFile("cut.mp4")} muted />`
   (the sound is added later, in stage 7). Graphics beats will cover it in stage 5.
5. **Push-ins:** for each `face` beat with a `pushin`, scale the video from `pushin.from` to
   `pushin.to` with the style's easing across the whole beat, with the transform origin at the measured
   face centre for that beat (from `faces.json`, averaged over the beat). Clamp so the scaled frame
   always covers the screen (no black edges). The plan already decided continuation vs a size change
   at a jump cut (stage 3, step 10): follow it.
6. **Captions**, from `words_cut.json`, exactly as the active style's `STYLE.md` → Captions and
   `theme.json` → `captions` describe them. Styles differ a lot here, so read them first:
   - **Where captions appear** (`captions.coverage`): `"all-face"` (the default: every face beat, and
     `split` beats only if the style says so), `"hook-then-keywords"` (every face line in the hook,
     then only short key phrases the plan marks), `"keywords"` or `"none"`. For keyword-only coverage,
     pick the key phrases in this stage (the line's number, name or punchline, 1–4 words) and list them
     in the report.
   - **What a caption looks like** (`captions.layout`): `"line"` (one line of text, the default) or a
     richer layout the style describes (e.g. two tiers: a small lead-in line over a big key phrase;
     word-by-word reveals). Build a caption component that matches the style's description; extend
     `tools/make_captions.py` rather than forcing the style into one line.
   Write the chunker as `tools/make_captions.py` (reused on every video):
   - **Chunking recipe:** within each face beat, choose break points by lowest total cost (dynamic
     programming over the words, or try every split for short lines):
     - hard limits from the style: `maxWordsPerChunk`, `maxCharsPerLine` × `lines`;
     - every chunk costs 0.5 and every ordinary break costs 1 (so the chunker doesn't over-split);
     - break **after** punctuation (. ? ! , : ;) and **before** "and, but, so, because, for, with,
       without, to, by, which, that, when, if" (cost 0);
     - never split a name, a number and the thing it counts ("8 clips", "2-hour video"), or
       "Claude Code"-type product names (forbidden);
     - a chunk that **ends** on a weak word (a, an, the, of, to, my, your, our, this, it, is, in, on, at,
       for, and, but, so, with) costs 3;
     - ties → prefer the more even chunk lengths;
     - a one-word chunk costs 4 (unless the word is emphatic and said alone);
     - a chunk on screen for under 0.5 s costs 3;
     - `plan.json` → `caption_breaks_before` (manual overrides) always wins. Stage 4 may add to it
       (that's the one part of the plan this stage edits); note it in the report.
     - If a phrase can't fit `maxCharsPerLine` without an ugly split, going over by 2–3 characters is
       better than a bad break.
     Good: "This prompt did everything" / "without me touching a thing". Bad: "for this raw talking
     head" / "video".
   - **Timing:** each chunk is fully visible on its first word: it starts `captions.enter.frames`
     frames before that word's start, and stays until the next chunk starts, or until the beat ends.
     Hide it during pauses longer than ~0.6 s.
   - Style per `theme.json` → `captions` (font, size, position, colour, highlight rule, shadow or box,
     entry animation, case).
   - Text exactly as in `words_cut.json` with the corrected spellings. Strip trailing commas and
     full stops at chunk ends; keep ? and !.
   - **Readability:** sample the video pixels behind the caption band across the face beats. Use the
     **share of light pixels**, not the average (a dark mic arm across a light shirt averages to "dark"):
     if more than ~25% of the band is light (luminance above ~0.6) or it's busy (strong edges), use the
     style's `captions.fallback` (stronger shadow first; the box if the shadow isn't clearly enough at
     full size). Judge it on a full-size crop, not a thumbnail. Say what you chose in the report. Don't
     invent a different treatment.
7. **Lower thirds** (`lowerthird` beats over the face) are built in stage 5 with the other graphics.

### C. Check
8. Render 6 stills with the Remotion CLI (`npx remotion still … --frame=N`, ~10–15 s each; for a run
   of frames `npx remotion render … --sequence --frames=a-b`, which bundles only once). Don't write your
   own bundling script with `@remotion/bundler`/`@remotion/renderer` for this: it can hang on Windows.
   Stills at: the start of the first face beat, the peak of the three
   strongest push-ins, two caption chunks with a highlighted word. Put them in one contact sheet image
   and look at it: face centred and not cropped at the peak, captions inside the safe margins, readable,
   spelled right, highlight on the right word.
9. Render a 10–15 s preview of a face-heavy stretch that includes a join between two takes
   (`--frames=a-b`) and check the push-in is smooth (the mean difference between consecutive frames has
   no spikes except at the joins), and that every jump cut between takes shows a size change. Fix and
   re-check. Write `reports/04-captions-and-push-ins.md` last.
