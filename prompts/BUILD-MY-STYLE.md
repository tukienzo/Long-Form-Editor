# Build your own style

**What it does:** you give Claude ONE reference: a YouTube video whose editing you love, a few
screenshots, or your brand guidelines PDF. Claude studies it like a professional editor: measures its
colours, fonts, captions, graphics, motion, pacing and sound. Then it writes your own style guide and
theme, renders test frames next to the reference to prove it matches, and switches your workflow to it.
Your next edit (or a re-edit of the last one) comes out in that style.
**Time:** 20–40 minutes.
**You get:** a new folder in `styles/` with your style guide, a side-by-side comparison image, and
your workflow set to use it.

Your style is *inspired by* the reference's design decisions. It never copies their logo, name,
characters, artwork or paid fonts: those belong to them.

## Paste this (pick ONE reference)

```
Build my own editing style from this reference. Read prompts/BUILD-MY-STYLE.md and follow it.
Reference: <paste a YouTube link, OR "the screenshots in input/style-reference", OR "the PDF in input/style-reference">
Name it: <a short name, e.g. my-style>
```

Tips for a good reference:
- **A YouTube video:** pick one where the editing is typical for that creator, with talking to camera
  and on-screen graphics, ideally 5–20 minutes long. A link to a specific video, not a channel.
- **Screenshots:** 6–15 of them, taken from videos in the style you want: some with captions on the
  person, some full-screen graphics (titles, numbers, lists). Put them in `input/style-reference/`.
  (Windows: pause the video and press Win + Shift + S. Mac: Cmd + Shift + 4.)
- **A brand PDF:** your brand guidelines (colours, fonts, logo rules) in `input/style-reference/`.
  Claude designs the motion and captions to fit your brand. Add a logo file (PNG/SVG) there if you
  want it used.

This is step 2 of the pack, right after setup: build your style before your first edit. Then edit:
```
Edit my video from start to finish. Read CLAUDE.md and prompts/RUN-ALL.md, then run every stage in order without stopping unless a stage tells you to stop.
```
Already edited a video in another style? Re-edit it in your new one:
```
Re-edit my last video in my new style. Keep the rough cut. Read prompts/RUN-ALL.md and run stages 3 to 8.
```

---

## Instructions for Claude

Work in `styles/<name>/` (create it) and keep scratch material in `styles/_study/<name>/` (frames,
downloads; not part of the style). Write reusable scripts in `tools/` (`tools/style_study.py` etc.).
Look at images yourself: you are the editor here; numbers support your eye, they don't replace it.

### A. Get the reference material
1. **YouTube link:** check `yt-dlp` (install per `00-setup.md` if missing). Download the video at up to
   1080p for private study only:
   `python -m yt_dlp --js-runtimes node -f "bv*[height<=1080]+ba/b[height<=1080]" --merge-output-format mp4 -o "styles/_study/<name>/ref.%(ext)s" <url>`
   plus its metadata (`--write-info-json --skip-download` for title, chapters, duration).
   - **`--js-runtimes node` is required:** YouTube downloads now need a JavaScript runtime, and
     yt-dlp only looks for Deno by default. Node is already installed (stage 0), so point yt-dlp to it.
     Without it you get "No supported JavaScript runtime" and missing formats.
   - If the download fails (sign-in required, age-restricted, blocked, a Short or a live stream), try
     updating yt-dlp once (`python -m pip install -U yt-dlp`). If it still fails, ask the person for
     screenshots instead (explain how, in one message), or for a different video.
   - For long references (> 20 min) study three windows: the first 3 minutes (the hook is the most
     edited part), one in the middle, and the last 2 minutes.
2. **Screenshots:** read every image in `input/style-reference/`. Note their resolution; scale
   measurements to 1920×1080.
3. **Brand PDF:** extract the text (colours as hex/RGB/CMYK, font names, rules) and render the pages
   to images to look at them (`pip install pymupdf` if needed). CMYK → convert to sRGB hex. Brand fonts
   that aren't free: find the closest free Google Font. A logo file provided → it may be used in the
   style (intro/outro tag, lower third), as the brand owner provided it.

### B. Study it like an editor (video references; for screenshots/PDF do what applies)
Write every finding with evidence (timestamps or file names) in `styles/<name>/reference-study.md`.

4. **Map the video.** Use the reference's real frame rate (often 23.976 or 25, not 30). Scene-change detection (ffmpeg `select='gt(scene,0.3)',showinfo`; lower the threshold to ~0.08 if the edit cuts between plain cards or similar-looking shots, and check a few minutes by eye) → cuts per
   minute and average shot length. Sample one frame every 2 s plus every scene change; build contact
   sheets (20 thumbnails per image, each labelled with its timestamp) and **look at all of them.**
   Classify every sample: bare talking head · talking head + captions · talking head + overlay
   (lower third, sticker, side text) · full-screen graphic · B-roll footage · screen recording ·
   split screen. Report the share of runtime of each, and how dense the first 30 s is vs the rest.
5. **Colour.** From the full-screen graphic frames: cluster the colours (k-means, 6–8 colours,
   ignoring tiny clusters) → background, surface, text, accent(s), and their share. From caption frames:
   caption text colour, highlight colour, outline/box colour. Check with your eye that the picked hex
   values are the intended design colours, not compression noise or video footage.
6. **Typography.** Crop and enlarge text from 6–10 frames (titles, numbers, captions, labels). Describe
   each: serif / sans (geometric, grotesk, humanist) / condensed / rounded / mono / handwritten;
   weight; case (UPPER, Title, sentence); letter spacing; alignment; line height. Pick the closest
   **free** fonts (Google Fonts), max 2 families. Note the substitution honestly ("the reference uses
   a paid geometric sans; Montserrat ExtraBold is the closest free match").
7. **Captions.** Position (height as a fraction of the frame), size (cap height in px at 1080p),
   words per chunk and lines, case, colour, highlight rule (which words get colour), box/outline/
   shadow, and the animation: extract every frame of 1 s around 3 caption changes and describe how a
   chunk appears (cut, fade, pop/scale, word-by-word, karaoke fill) and how fast.
8. **Graphic vocabulary.** List each recurring graphic type the reference uses (e.g. big number card,
   text card, icon list, screenshot in a frame, map, chart, quote, comparison, kinetic title) with 1–2
   example timestamps, its layout (centred / left, margins, background), and how often it appears.
9. **Motion.** At 4–6 graphic entrances, extract every frame for ~1 s. Measure the entry length in
   frames, the kind (cut, fade, slide from where, scale, mask wipe, typewriter), the easing (snappy
   start/soft landing, bouncy overshoot, linear), how elements leave (cut / animate out), and stagger
   between elements. On the talking head: zooms/punch-ins (measure scale change between frames; how
   often; smooth or instant), camera shake, transitions between shots (hard cut, whip, flash, zoom).
10. **Sound** (from the audio): is there music under the talking (compare loudness in pauses with
   loudness of silence elsewhere; describe the energy/mood you can measure: tempo, density), and how
   many sharp sound effects land on visual events (count transients that coincide with scene changes or
   graphic entrances per minute) → sfxDensity `none` / `low` / `medium` / `high`.
11. **Pacing.** Graphics per minute, average graphic duration, longest bare-face stretch, how the
   hook differs from the body.
12. For screenshots / PDF only, items 4, 9, 10 and 11 can't be measured: choose sensible values that
   fit the look (calmer brands → slower, sparser; energetic → faster, denser) and say they're chosen,
   not measured.

### C. Write the style
13. Write `styles/<name>/STYLE.md` with **the same sections as `styles/starter/STYLE.md`**:
   the feel (2–3 sentences), palette, type, layout (including **composition**: where the content block
   sits and how much of the frame it fills, measured from the reference's graphics: a style that fills
   the frame must say so, or the build comes out small and empty), motion, captions, push-ins, graphic types (one
   subsection per type, precise enough to build: positions, sizes, colours, what animates, timings),
   density, sound. Add a final section **"What we did not copy"**: logos, names, characters,
   artwork, paid fonts replaced.
   - **Text behind the speaker** (big words or numbers that the person stands in front of) is buildable:
     cut the person out of each frame with a free segmentation model (e.g. MediaPipe's selfie/person
     segmenter, Apache-2.0: `pip install mediapipe` plus its model file from Google's site), save the
     mask as a video, and layer: background → text → person. Write it as `tools/person_matte.py`.
   - Only include graphic types that can be built cleanly in code (Remotion: shapes, text, numbers,
     icons drawn as simple shapes, the person's own images/screenshots, the camera footage). If the
     reference relies on things the workflow can't make (custom illustration, 3D, stock footage),
     describe the closest buildable equivalent and say so.
   - Push-in and caption rules must respect `guides/editing-rules.md` §5 (face centred, the size caps).
   - If the reference uses no captions, no zooms or no sound effects, the style says so (`captions.coverage: "none"`, push-ins off, `sfxDensity: "none"`): faithfully copying an absence is part of the look. Keep only the craft rules (e.g. a size change to hide jump cuts).
   - Write the style for **any** video by this person, not for the clip you tested on: no facts about
     one recording (its shirt colour, its words, its chapter names) in `STYLE.md`; put those in
     `reference-study.md` as test notes.
14. Write `styles/<name>/theme.json` in the format of `styles/README.md`, with every value from the
   study. Every style needs a `captions.fallback` (how captions stay readable on a light or busy
   background) that fits the look.

### D. Prove it matches (this is the step that makes it real)
15. Build a small Remotion test project in `styles/_study/<name>/test/` (a plain project with one
   composition per test still; take package versions and fonts from `tools/remotion-template/` if it
   exists, and copy an existing project's downloaded headless browser instead of downloading it again)
   and render a **style test sheet**: 6 stills at 1920×1080 in the new style: a caption over a face frame
   (use a frame from the person's latest **rough cut**, `projects/<video>/02-rough-cut/cut.mp4`, which
   has no captions burned in; otherwise a plain mid-grey placeholder with a face-sized ellipse), a title, a number, a
   list, a statement, and the reference's most characteristic graphic type.
16. Make `styles/<name>/samples/compare.png`: each test still next to the closest reference frame,
   labelled. Put each test still in the same kind of shot as its reference frame (a number over the
   face if the reference shows it over the face). The person's set, lighting and clothes will differ
   from the reference: judge the editing (type, colour, layout, motion), not the room. This image is for
   the person's private use: it contains frames of someone else's video. **Look at it critically**, as the person would: does it read as the same family of
   editing? Check colours, font character, weight, sizes, spacing, caption treatment. Fix the theme
   and the descriptions and re-render, up to 3 rounds, until it clearly matches (or until the remaining
   difference is something you can't build; say what).
17. Keep only the comparison image and the test stills in `samples/`. Remove the downloaded reference
   video, bulk frames and the test project's `node_modules` (~400 MB) from `styles/_study/<name>/`
   when done (they were for study only; keep `reference-study.md` and the test project's source).
   If the style's graphics were built as test components, copy them to
   `tools/remotion-template/src/graphics-<name>/` so stage 5 can start from them.

### E. Switch to it
18. Write `<name>` into `styles/active-style.txt`. Log the build's start and end time and how long each
   part took at the top of `reference-study.md` (that file is this prompt's report).
19. Tell the person, in plain words: what you learned from the reference (5–8 bullets: "big bold
   white captions with a yellow keyword", "numbers fill the screen", "fast: a new graphic every
   ~8 seconds"), what you changed because it couldn't or shouldn't be copied, where the comparison image
   is, and the exact next prompt: if `projects/` has no finished video yet, the edit prompt
   (`Edit my video from start to finish. Read CLAUDE.md and prompts/RUN-ALL.md, then run every stage in order without stopping unless a stage tells you to stop.`,
   after putting their recording in `input/`); if they already edited a video, the re-edit prompt
   (`Re-edit my last video in my new style. Keep the rough cut. Read prompts/RUN-ALL.md and run stages 3 to 8.`).
   If this build was started from RUN-ALL (an edit prompt with a reference), don't stop here: go
   straight on with the edit.
   When re-editing, the new style's components are built fresh in stage 5 (the old style's graphics
   don't carry over), and the rough cut, transcript and face positions are reused.
