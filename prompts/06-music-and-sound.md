# Stage 6: Music and sound effects

**What it does:** picks background music that follows the emotion of your video, places it under your
voice at the right level, adds the chapter transitions and the style's sound effects, and mixes all of
it into one sound file.
**Time:** 5–15 minutes (longer the first time, if music has to be downloaded).
**You get:** `stem.wav` (all the music and effects) and a sound report naming every track and why.

## Paste this

```
Add the music and sound effects to my video. Read prompts/06-music-and-sound.md and follow it.
```

---

## Instructions for Claude

Read `guides/editing-rules.md` §6–§7, `guides/music-and-sound.md`, the style's `theme.json` → `sound`,
`plan.json`, and use `02-rough-cut/cut_voice.wav` as the voice. Work in `projects/<video>/05-sound/`.
Write the logic as `tools/build_stem.py` driven by `music_plan.json`, so a change re-renders in minutes.

### A. Get music
0. If the style has no music (`sound.musicCoverage: "none"`, or STYLE.md says so), skip A–B: the stem is
   the style's effects only, or digital silence of exactly the video's length if it has none.
1. Use the first available source from `guides/music-and-sound.md`: files already in `library/music/`,
   then Epidemic Sound (connector), then the free automatic library. Need: enough different tracks for
   the sections (usually 3–6). Don't reuse a track in two non-neighbouring sections. Free downloads can
   be slow (5–12 MB each, a few minutes for 8): tell the person and download in the background.
2. **Measure every candidate** (Python, librosa): length, tempo (BPM; catalogue BPMs are sometimes
   double the felt tempo, trust your measurement), the loudness curve over time (1 s windows), where the
   energy kicks in (the first sustained rise after any quiet intro), the loud and quiet parts, beat/bar
   positions, and **drop-outs at 100 ms resolution**: a track that falls ~20 dB or more for 0.2 s or
   longer in the middle is stop-start and will leave holes under the voice: reject it (1 s windows hide
   this). Note "dense and bright" tracks (more than ~4 onsets per second or a spectral centroid above
   ~2 kHz). Write a one-line character for each from the measurements (say they're measured, not
   listened to).

### B. Plan the sections
3. Sections follow the chapters in `plan.json`: the hook/intro, each chapter, the ending. Give each a
   target energy: intro = high, **chapter 1 = keeps the intro's energy**, middle chapters can settle
   (but never flat or sleepy), the ending can lift again before the last line.
   - **Short videos (under ~90 s):** one track for the whole video (two at most), and at most one
     riser + hit transition. Three tracks and two transitions in 20 seconds sounds busy. With one track,
     "the music starts hard" at the transition means: the bed dips under the riser and the same track
     re-enters at full level on the hit frame, from a different phrase start.
4. For each section choose a track whose measured energy matches, and an **offset** inside the track
   where its energy kicks in, on a beat. If the track runs out before the section ends, loop it back by a
   whole number of bars with a ~1.5 s equal-power crossfade centred in a pause between words, so the bed
   never gaps or restarts abruptly.
5. Write `music_plan.json`: per section: start/end time in the video, track file, offset, loops,
   level, fades. All file paths in it are relative to the editing folder (where `CLAUDE.md` is). Music
   stops ~0.5 s before the **last line**: the last line is voice only.

### C. Sound effects (from the style)
6. Read `theme.json` → `sound.sfxDensity` and `STYLE.md` → Sound for exactly which events get a sound.
   Density means sounds per minute of video, not per element: `low` ≈ 1–3 a minute, `medium-low` ≈ 3–6,
   `medium` ≈ 6–12, `high` ≈ 12+. When a style says "a pop per row", thin long runs (e.g. one pop on the
   first and last row of a 5-row list) to stay inside the density.
   Build the cue list from `plan.json`: every `chapter_open` beat gets a **riser that peaks on its first
   frame** and a **soft hit** whose attack is on that frame, and the next section's music starts hard on
   that frame. Other cues only as the style lists (e.g. a tick when a `stat` number lands, at its
   reveal frame).
7. Sound files: from `library/sfx/` if suitable, else generate them (`tools/make_sfx.py`, see
   `guides/music-and-sound.md`). Trim any silence before a hit's attack so it lands on the frame.

### D. Mix the stem
8. Build `stem.wav` (48 kHz stereo, exactly the cut's length to the sample). **Measure the voice the way
   it will play in the final**: the same channel layout as the stem (a mono voice file played on both
   channels of a stereo mix measures ~3 dB louder than the mono file on its own). Compare like with
   like, or every voice-to-music gap is off by 3 dB.
   - **Level-ride** each music section first (smooth its loudness over ~3 s windows so no part jumps
     out), then duck it ~3 dB while the voice is speaking (attack ~50 ms, release ~400 ms) so it
     breathes up slightly in pauses, then set its level so the music sits **`sound.musicGapDb`
     (default 15) dB under the voice in speech, measured after ducking** (short-term loudness of voice
     vs music over the section's speech parts). A dense, bright track gets ~1.5 dB more room.
   - Sound effects: in speech, 10–17 dB under the voice. Short clicks and ticks (under ~100 ms) read
     quieter on a loudness meter than they sound: set them by peak, at the quiet end (about 17 dB under
     the voice's peaks). Measure each cue's timing on its own track (a riser still sounding can hide a
     hit's attack). Every section and cue ends on a short ramp (~5 ms) so nothing clicks. The chapter hit is the one effect allowed to
     be about as loud as the voice (0 to +1 dB, measured over its loudest 400 ms vs the voice around
     it), **and its peak must stay at least 3 dB below the final limiter's ceiling** so the master
     limiter never squashes it (that would dip the first word after it). Soften the hit (slower attack,
     less low end) rather than letting the limiter do it. When the person is talking over the chapter
     opener, the hit goes ~2 dB lower still.
   - Short loudness windows: pyloudnorm returns −inf on windows of 400 ms or less; use ffmpeg's
     `ebur128` momentary loudness or plain RMS in dB for short windows.
   - A peak limiter at −1 dBFS on the stem if anything peaks.
9. **Check by measurement:** the voice-to-music gap per section (all within ~1.5 dB of each other),
   the music's short-term loudness spread across the video (smaller is better; say the number), every
   riser peak and hit attack within 1 frame of its target, silence under the last line, no clicks at
   loops or section changes, and **no holes in the music bed anywhere** (measure the built bed at
   100 ms: nothing falls ~20 dB below its neighbours under speech, except the deliberate last-line
   silence). Plot voice, music and effects loudness over time as one image and look at it.
10. Write `05-sound/sound-report.md`: tracks used with source and licence, why each fits its section,
   the measured gaps, the cue list; `06-final/credits.txt` with any required credit lines (or "no
   credit needed" and why); and, last, the stage report `reports/06-music-and-sound.md` (a short
   summary pointing to the sound report).
