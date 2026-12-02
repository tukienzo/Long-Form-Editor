# Stage 9: Fix rounds (asking for changes)

**What it does:** you watch the video and tell Claude what to change, in your own words, with times.
Claude fixes each note, re-checks, makes a new version, and shows you a table of exactly what it did.
**Time:** 5–30 minutes per round, depending on the notes. Sound-only changes are the fastest.
**You get:** a new version (`... - FINAL v2.mp4`) and a fix table.

## Paste this (then your notes)

```
Here are my changes. Read prompts/09-fix-round.md and follow it.

1. 0:42 – <what to change>
2. 1:15 – <what to change>
3. everywhere – <a change for the whole video>
```

Tips for good notes: give the time from the video player, say what's wrong and, if you know, what you
want instead. "Make it pop more" is fine too: Claude will decide how.

---

## Instructions for Claude

1. **Re-read the project from disk** first; the person may have changed files.
2. Create `projects/<video>/reports/fix-round-N.md` (N = 1, 2, …). Copy the notes in, in their order:
   - **Global rules first:** any note that is really a rule for the whole video ("captions bigger",
     "no music in chapter 3", "never blur my link") becomes G1, G2… at the top and is applied
     everywhere, not just where they noticed it. If it would apply to future videos too, add it to the
     active style's `STYLE.md` under "Owner's rules" (and the `theme.json` value if it's a number).
   - Then one row per note: # · time · their note · planned fix · done in (version).
   - Notes are numbered across rounds (round 2 continues after round 1's last number).
3. Map each time in the notes to the right place: the final's timeline = the plan's timeline. Look at
   the frames and the words around that time before deciding what they mean.
4. Fix each note with the lightest change that does exactly what was asked:
   - wording/spelling on a graphic or caption → edit `plan.json` / `words_cut.json`, re-render only
     what changed if possible (render the changed frame ranges and splice, or re-render the picture);
   - a graphic's timing → move its beat/reveal frames;
   - a cut ("cut this pause", "you cut a word") → adjust `keep.json`, re-render the cut, then
     re-time the plan (shift every later beat by the length change) and re-render the picture and the
     stem; never leave the sound and picture out of step;
   - music, levels, sound effects → `music_plan.json` / cues → rebuild `stem.wav` → master → re-combine
     with the existing `picture.mp4` (no picture render);
   - "if that's hard, do X instead" → try the main ask first; fall back only with a reason.
   Anything the person removed or changed by hand stays as they left it.
5. Version everything (`_v2`). Re-run the parts of stage 8 that the fixes touched, on the new final.
6. End the round with this table in chat (and in the tracker file):

   | # | Your note | Done exactly as asked? | If not, what I did instead and why |
   |---|---|---|---|

   Then the 2–3 spots to check first in the new version, and where the file is.
7. When the person says the video is final: add a cumulative table of every note across all rounds to
   the last tracker (total line: "23 notes, 23 handled"), and offer to tidy up: move superseded
   versions, previews and intermediate files to the Recycle Bin / Trash (never a permanent delete),
   keeping the FINAL, the reports, the transcripts, `plan.json`, `keep.json`, `music_plan.json`,
   `voice_final.wav`, `master.wav` and `picture.mp4`.
