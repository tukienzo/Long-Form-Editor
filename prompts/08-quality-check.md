# Stage 8: Quality check

**What it does:** Claude checks the finished video the way a picky editor would: every cut, every
graphic, every push-in, the sound and the loudness, by measuring and by looking at frames.
**Time:** 5–15 minutes.
**You get:** a short QC report with "look at these first" timestamps, and fixes already made for
anything it found.

## Paste this

```
Quality-check my finished video. Read prompts/08-quality-check.md and follow it.
```

---

## Instructions for Claude

Read `guides/editing-rules.md` §9. Every automatic check must count the frames or samples it actually
looked at and fail if that's zero or less than asked: "0 problems" on no data is not a pass. Check the FINAL file (`06-final/<Video> - FINAL.mp4`), not the
intermediate files. Fix what you find (the right earlier stage's way: plan → re-render the beat,
cut → re-cut, sound → re-mix), version everything, and re-check after fixing.

1. **Format:** 1920×1080, 30 fps constant, H.264 + AAC, duration as expected, plays from start to end
   (decode the whole file once with `ffmpeg -v error -i file -f null -` and report any errors).
2. **Loudness:** −14 LUFS ±0.2 integrated, true peak ≤ −1 dBTP, measured on the final file.
3. **Cuts:** at every join from `keep.json` (mapped to the cut timeline), check the audio 100 ms each
   side: no clipped first/last syllable, no breath, no click, no leftover word fragment. Measure pauses
   from the audio energy, never from Whisper's word times (its word end times can be 100–300 ms early). Re-transcribe
   the final's audio and diff it against stage 2's transcription of the cut (the raw Whisper output,
   not the corrected `words_cut.json`), with case, hyphens and punctuation removed. Only a word that is
   missing or extra **at a join** points to a problem; differences elsewhere are transcriber noise.
4. **Graphics:** contact sheets of frames 0, 6 and 10 and the after-last-reveal frame of every graphic
   beat, from the FINAL file (no graphic may show an empty or near-empty field at frame 6 or 10). Text vs the words under it, numbers, spelling, margins, no overlaps,
   nothing revealed early, style consistent. **Flash scan:** no face frame between back-to-back graphics.
5. **Reveal timing:** for 5 representative reveals, find the first frame the element is visible
   (pixel difference inside the element's own area, frame by frame from a few frames before its
   planned reveal) and the word's start: the element must appear on the word or up to ~0.25 s before,
   never after. Write this as `tools/check_reveals.py`.
6. **Push-ins:** the peak frame of each: run the face detector from stage 3 on the final at that frame
   and on the cut at the same frame (scaled): face centred (within ~6% of the frame width of its
   unzoomed position), head not cropped. No two neighbouring push-ins at the same level, and **every
   rough-cut join between two face shots has a size change** (no same-size jump cut).
7. **Captions:** spot-check 10 chunks **at full size** (crop the caption band at 1920 px wide; small
   contact-sheet thumbnails hide readability problems): correct words and spelling, readable, inside
   the safe area, never on top of a full-screen graphic.
8. **Sound:** music under the voice everywhere (voice clearly on top), no gaps in the bed, chapter
   transitions land on their frames, the last line is voice only, no clicks at loops.
9. **Privacy and honesty:** no other person's private information readable; every "real" thing shown is
   real; no invented numbers.
10. Write `reports/08-quality-check.md` (last): what passed (with numbers), what you fixed (and the new version), and
    **"Look at these first"**: the 3–8 moments most likely to need the person's eye (closest cuts, the
    densest graphic, the loudest music moment, anything you weren't sure about), with timestamps.
11. Finish with a message to the person: where the final file is, its length, the 3 things to watch
    first, the YouTube description credit text (from `credits.txt`) if any, and how to ask for changes:
    "Tell me what to change, with the time in the video, in any words. For example: '1:23 the caption
    is wrong' or 'the music in chapter 2 is too loud'."
