# Stage 3: The edit plan

**What it does:** Claude reads your cut transcript like an editor and decides, line by line, what's on
screen: your face with captions, or a graphic, and which graphic. It splits the video into chapters and
times every graphic to your words.
**Time:** 3–10 minutes.
**You get:** `edit-plan.md`, a readable table of every moment in the video. You don't need to approve
it: read it if you're curious. If Claude needs a real screenshot or image of something you mention, it
asks once, here.

## Paste this

```
Plan the edit for my video. Read prompts/03-edit-plan.md and follow it.
```

---

## Instructions for Claude

Read `guides/editing-rules.md` §3–§5, the active style's `STYLE.md` and `theme.json`, and
`projects/<video>/02-rough-cut/words_cut.json`. Plan from the cut transcript only.

1. **Understand the video.** Write a 3-line summary: who it's for, the promise, the payoff. Identify:
   the hook (first ~10–30 s), the chapters (2–6), the ending/CTA.
2. **Segment into lines.** Split the transcript into lines (one idea each, usually one sentence) with
   start/end word indices and times. Number them L01, L02, …
3. **Mark every line** with one role:
   - `HOOK` (the opening promise and its proof),
   - `VALUE` (carries information: a number, a name, a list item, a step, a comparison, a quote, a
     result),
   - `SETUP` (a transition, a question to the viewer, a promise, reassurance, "here's the thing"),
   - `STORY` (narrative, emotion),
   - `CTA` (subscribe, link, offer).
4. **Choose what's on screen for each line,** using the one test (value or retention, else nothing):
   - `VALUE` lines → a graphic of the right type from the style's `graphics.types`:
     a number → `stat`; several items → `list` (one persistent graphic); a process → `steps`;
     before/after, good/bad → `compare`; a key sentence → `statement`; something someone said → `quote`;
     a real thing the person has an asset for → `image`; an explanation where the face matters →
     `split`.
   - `SETUP` and `STORY` lines → face with captions and a push-in (these are the breathers).
   - `split` beats show no captions (their points carry the words) unless the style says otherwise;
     set `"captions": false` on them.
   - `HOOK` → face until the first word carrying the hook's visual, then dense graphics.
   - Chapter starts → `title` (if the style has it) or the chapter's first graphic, marked
     `chapter_open: true` (the sound stage puts the transition there).
   - Name/link the viewer should remember → `lowerthird` over the face (not full screen).
   - Don't put the same graphic type twice in a row (except a list continuing). Don't use a type the
     style doesn't define.
   - Lists with more than 5 spoken items: split into two list graphics back to back (part 1, part 2),
     never merge two items into one row (the second would appear before it's said).
5. **Check density** against the style (`graphics.shareOfRuntime`, `maxGapSeconds`): too many graphics
   → drop the weakest (the ones that only repeat the words); too few → find the next strongest VALUE
   line. The hook is always the densest part. A `split` counts as half (the face is still on screen);
   a `lowerthird` doesn't count.
   - **Short videos (cut under ~90 s):** no `title` cards (they'd eat the runtime) unless the style
     makes the title its signature, then at most one, short (≤ 1.5 s); at most an intro,
     one chapter and an ending (no ending section if there's no call to action), and density by count
     instead of time windows: about one graphic per 8–15 s, within the style's share of runtime.
   - **The hook** = the opening promise and its proof, up to the first chapter break, usually the first
     30–60 s. Scale the style's hook to the video: a style measured on a 10-minute reference with a 30 s hook
     means "the first ~5% of the runtime, at least ~10 s" on a short video. The hook is the opening
     promise and its proof; if the script's hook runs longer than the style's, keep the style's density
     for the first ~30 s and then ease into the body's density.
   - **Counting share of runtime** (one way, everywhere): full-screen graphics count fully, `split` and
     side panels count half, graphics over the face (numbers, keyword captions, tags) don't count. A
     style's target means this count.
   - The style's share of runtime is a target, not a hard wall: a few percent over is fine when every
     graphic passes the one test; say so in the report.
   - **When rules conflict, this order wins:** honesty (real things, right numbers) → reveals on their
     word → no face flashes / no cut inside a word → the style's density → chapter openers → variety.
6. **Write the content** of each graphic: the shortest words that carry the point, using the speaker's
   own key words. Headings ≤ 8 words, list items ≤ 5 words. Numbers exactly as said.
7. **Time it to the words** (frames at 30 fps, `frame = round(seconds × 30)`):
   - a beat starts on the first word of its line (graphics) and ends where the next beat starts;
   - beats cover the whole video with no gaps and no overlaps;
   - every element that belongs to a word gets a `reveal` at that word's start, 2–4 frames early;
   - a face gap under 0.4 s between two graphics → extend the first graphic instead;
   - in/out points never inside a word;
   - **beat edges snap to rough-cut joins:** if a join (from `keep.json`, mapped to the cut timeline)
     lies within ~0.5 s of a beat edge (before or after it) and in a pause, put the edge exactly on the
     join. When a join and Whisper's word time disagree, trust the join: Whisper often starts the first
     word after a join up to 0.3 s early. Otherwise
     a few frames of the next take flash before a graphic, or a face beat starts with a jump cut;
   - **counters:** a `stat` number counts up only if it's 10 or more AND the graphic is already on
     screen at least 20 frames before the number is said; otherwise the number appears whole, on its
     word;
   - when a face beat ends mid-sentence because a graphic starts, try to move that edge to the nearest
     phrase boundary within ~0.3 s so the caption doesn't end on "of" or "the";
   - **no face slivers:** a face beat shorter than ~0.4 s between two graphics is merged into the
     neighbouring graphic (extend it), never left as a few frames of face;
   - **no empty lead-in:** a graphic's first element appears within ~6 frames of the graphic's start;
     "near-empty" means less than ~15% of the frame carries content at frame 10, and a graphic that
     builds word by word opens on its heading or label first
     (after the style's own entrance transition, if it has one, e.g. a dip to colour).
     If snapping the start to a join leaves a longer gap before the key word, reveal the first element
     (usually the heading) on the first word of the clause instead.
8. **Assets:** if a beat needs something only the person has (the clip they say "take a look at" is
   about, a screenshot, a photo, a logo), check whether they already answered stage 2's asset message
   (look in `input/` for new files). Anything still missing goes in `plan.json` → `asset_requests`
   (what, why, which beat) and in ONE message to the person. Until it arrives, plan a typographic
   fallback (`statement`, `stat` or `quote`) marked `"fallback_for": "image"` if it still passes the one
   test; otherwise keep that line on the face. Don't stop the workflow waiting; when the asset arrives,
   swap it in (a fix round).
9. **Face positions:** run a face detector (OpenCV's built-in Haar cascade) on the cut video every
   0.5 s → `03-plan/faces.json`. Decode the video once, sequentially (ffmpeg with `fps=2` piped into
   the detector, or OpenCV reading frame by frame), never by seeking to each sample: seeking takes
   ~7 minutes on a 10-minute cut, a single pass about a minute. Smooth it (median over ~2 s). If no face is
   found for a stretch, note it (the push-ins there stay at 1.00).
10. **Push-ins:** for every `face` beat longer than the style's `everyFaceLineLongerThan`, set
   `pushin.from` and `pushin.to`:
   - after a graphic: start at 1.00 and push to a level from the style's `pushin.levels`;
   - after another face beat with **a rough-cut join between them** (a jump cut): start at a clearly
     different size (e.g. the previous beat ended at 1.08 → this one starts at 1.00 or 1.12). The size
     change at the cut hides the jump cut;
   - after another face beat in the same continuous take: continue from where it ended;
   - rotate the levels, never the same end level twice in a row; when two strong lines compete for
     the strongest push, the priority is punchline > number said on camera > direct question >
     first line of a chapter;
   - never above the camera's max (1.15 for 1080p and above, 1.12 for 720p sources: check stage 1's
     resolution).
11. Write `03-plan/plan.json` (format in `guides/file-formats.md`) and `03-plan/edit-plan.md`: a
   table, one row per beat: time · words (short) · on screen · why (value / retention). Then a short
   summary: number of graphics, share of runtime that's graphics, chapters with their start times.
12. Validate `plan.json` with a small script (`tools/validate_plan.py`): total frames = the cut's frame
   count, no gaps, no overlaps, every `type` exists in the style, every reveal inside its beat, **every
   reveal between ~0.25 s before its word and its word (not later, not earlier)**, and
   **every rough-cut join that falls between or inside face beats, or inside a `split`/side panel where
   the face shows, has a size change (or a cut to a graphic) across it** (map `keep.json`'s joins to the
   cut timeline; same scale on both sides = a visible jump cut = fail), and no face beat under ~0.4 s.
13. Write the stage report `reports/03-edit-plan.md` last.
