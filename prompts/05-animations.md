# Stage 5: Animations (the graphics)

**What it does:** builds every graphic in the plan in your style (titles, numbers, lists, steps,
comparisons, quotes, your screenshots), times each element to the word that introduces it, and renders
the full picture of your video.
**Time:** 15–45 minutes for a 10-minute video (building + checking + rendering; rendering alone is
roughly 1–4× the video's length on a normal laptop).
**You get:** `picture.mp4`: the finished picture, without sound yet.

## Paste this

```
Build the animations for my video. Read prompts/05-animations.md and follow it.
```

---

## Instructions for Claude

Read `guides/editing-rules.md` §3–§4, the active style's `STYLE.md` + `theme.json` (every graphic
type's description is the spec), and `plan.json`. Work in `projects/<video>/04-build/`.

### A. Build the graphic components once, then use them for every beat
1. For each graphic type used in the plan, write ONE React component (e.g. `src/graphics/Stat.tsx`)
   that takes the beat's `content` and `reveals` and draws it exactly as `STYLE.md` describes, with
   every colour, size, margin, font and timing read from `theme.json` (no hard-coded colours).
   Shared helpers: an `enter(frame, startFrame)` animation from `theme.motion`, a counter, a text-fit
   check.
   - If a style describes something the code can't reproduce well, build the closest clean version
     and note it in the report.
   - Save the components to `tools/remotion-template/src/graphics-<style>/` (e.g.
     `src/graphics-starter/`), so the next video in this style reuses them.
2. In `Main`, for each `graphic` / `split` / `lowerthird` beat, render its component inside a
   `<Sequence from={start_f} durationInFrames={end_f - start_f}>`. Full-screen graphics fully cover the
   face layer. `split` shows the face layer inside its frame. `lowerthird` sits over the face layer.
3. **Reveals:** each element appears at its `reveal.at_f` (relative to the beat start inside the
   Sequence), never later than its word. Elements not yet revealed are not drawn (or fully hidden).
   Lists: only spoken items are visible.
   - **No empty first frame:** a full-screen graphic cuts in hard, so if its first elements fade in
     from 0 the first frame is an empty background. Anything revealed on the cut-in frame starts ~3
     frames into its entrance animation, so the cut lands on something.
   - Have each component report its elements' pixel boxes (e.g. write them to `out/layout.json` from
     a debug still), so the reveal-timing check in stage 8 can measure each element's own area.
   - Graphics that start before their first key word may carry a short heading (in the style's heading
     type) so they never open on a near-empty frame.
4. **Text fit:** headings must fit inside the margins within the style's line limit. Measure (Remotion
   `measureText` from `@remotion/layout-utils`, or a fixed-width estimate) and, if too long, shorten
   the words in `plan.json` (keeping the speaker's key words), not the font size.
5. **Real assets** (`image` beats): copy the file into `public/`, fit inside the frame. Blur private
   details of other people (emails, phone numbers, names, keys) with a blur box over the region.
   If an asset hasn't arrived, use the planned fallback beat.

### B. Check before the full render (stills are fast, renders are slow)
6. For every graphic beat, render 4 stills: frames 0, 6 and 10 of the beat (frame 0 always looks fine; an
   empty or near-empty field shows up at frames 4–14), and the frame after its last reveal.
   Bundle once (`npx remotion bundle src/index.ts --out-dir build`) and then render each frame range
   from the bundle (`npx remotion render build Main out/seq --sequence --image-format=jpeg --frames=a-b`):
   no re-bundling, a few seconds per range. (Each plain `remotion still` call re-bundles: 10–30 s.)
   **Long videos (many graphics):** add a second composition, `Picks`, as long as `Main`, that shows
   `Main`'s frame number `picks[i]` at its own frame `i` (a list of frames read from a JSON file), and
   render `Picks` as one sequence: every frame you want to check, in one call (~45 s for 150 frames
   instead of ~10 minutes of single stills).
   When extracting a single frame N with ffmpeg, use `select=eq(n\,N)`: seeking by time can return
   frame N+1 and make everything look one frame early. Build a contact
   sheet per ~12 beats and look at every one, and open 2–3 of them at full size:
   - text matches the words under it, spelled right, numbers right;
   - nothing that should reveal on a word is already visible on the first frame;
   - inside the margins, nothing overlapping, nothing cut off;
   - the look matches `STYLE.md` (colours, fonts, alignment, accent used once).
   Fix and re-check until clean.
7. For `stat` counters, render 5 frames across the count and check every in-between value is sensible.

### C. Render the picture
8. Before rendering, check no other heavy render is running on the computer. Tell the person how long
   the render will take: about 2–4× the video's length on a normal laptop (a 5-minute video: 10–20
   minutes). Remotion's own first estimates can say "8 h remaining": ignore them, they settle after a
   minute. If you stop a render, make sure its leftover `node`/`chrome` processes stopped too (only the
   ones you started). Render the full video
   **muted**: `npx remotion render src/index.ts Main out/picture.mp4 --codec=h264 --crf=18 --muted`
   (add `--concurrency=<half the CPU cores>` if the computer struggles). This can take a while: tell the
   person roughly how long, and run it in the background if your environment allows it.
   - If the render fails part-way (timeouts, out of memory), render in chunks with `--frames=a-b`
     (e.g. 1500 frames each) and join them with ffmpeg's concat demuxer (`-c copy`).
9. Check the result: duration = `duration_f` / 30 (±1 frame); 1920×1080, 30 fps.
   **Every automatic check must prove it saw its data:** count the frames it actually extracted or
   measured and compare with what it asked for. A check that looked at 0 frames reports a failure, never
   "0 problems found" (a very long ffmpeg `select=eq(n,…)` filter can silently return nothing on
   Windows: extract frames in batches of ~30 terms, or by time).
   **Flash scan:** at every boundary between two back-to-back graphics, extract the boundary frame and
   the frames on each side and confirm no face frame appears between them (if there are no back-to-back
   graphics, say so). Contact-sheet the first frame **and the frame before it** for every beat in the
   final picture, including face-to-face boundaries: a rough-cut join between two face shots must show a
   size change (no same-size jump cut).
10. Write `reports/05-animations.md` (last): graphics built per type, anything you simplified, anything waiting
   for an asset, the render time.
