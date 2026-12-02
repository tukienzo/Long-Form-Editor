# Stage 2: Rough cut

**What it does:** removes the pauses, the retakes (when you said a line twice), false starts, stumbles
and dead air, so you sound sharp and fluent. Then it transcribes the cut video word by word, which every
later stage uses.
**Time:** about 5–15 minutes for a 10-minute recording (transcription is the slow part).
**You get:** `cut.mp4` (watch it: this is "you, with no mistakes"), a cut log listing what was removed
and why, and the transcript of the cut.

## Paste this

```
Do the rough cut of my video. Read prompts/02-rough-cut.md and follow it.
```

---

## Instructions for Claude

Read `tools/ENVIRONMENT.md`, `guides/editing-rules.md` §2 and `guides/file-formats.md` first. Write
the code as reusable scripts in `tools/` (e.g. `tools/transcribe.py`, `tools/rough_cut.py`,
`tools/render_cut.py`), driven by arguments, so the next video reuses them.

### A. Prepare
1. If the source has a variable frame rate, rotation, or isn't 30 fps, first make
   `02-rough-cut/source_cfr.mov`: constant 30 fps, rotation applied, original resolution, high quality
   (`-crf 12`), a keyframe every second (`-g 30`, so cutting segments later doesn't have to seek far),
   and the audio read the way stage 1's sync check chose, audio re-encoded as 48 kHz PCM (`pcm_s16le`; a `.mov` container accepts PCM on every
   ffmpeg version, `.mp4` doesn't always). All cut times refer to this file. (If the source is already
   a clean constant 30 fps file, use it directly.) Never write into `input/`.
2. Extract `02-rough-cut/source.wav` (48 kHz, mono, the voice channel found in stage 1).

### B. Transcribe the raw recording
3. Tell the person roughly how long transcription takes (about a third of the recording's length on a
   normal laptop CPU) and print progress as segments come out, so they never see a silent minute.
   Run faster-whisper with the settings that passed the setup smoke test (`tools/ENVIRONMENT.md`:
   `small` on CPU, `medium` only with a working GPU), audio decoded by ffmpeg and passed as a numpy
   array, and these options:
   `word_timestamps=True`, `beam_size=5`, `vad_filter=False` (the voice filter drops quiet words),
   **`condition_on_previous_text=False`**, language detected or the person's language.
   - Why `condition_on_previous_text=False`: with the default, Whisper "remembers" the previous
     sentence and **skips repeated takes**: it transcribes one take and stretches a single word over
     the others. Those repeated takes are exactly what the rough cut must find.
4. **Coverage check (mandatory):** every voiced second of the audio must be covered by transcribed
   words. Compute the voiced frames from the energy envelope (step 6 below) and compare:
   - **a hole:** a voiced stretch of ≥ 0.5 s with no word on it that reaches within ~20 dB of the
     speech level (quieter stretches are breaths or murmurs, not words) → cut that stretch (plus ~1.5 s each
     side: Whisper needs context, and short snippets come back empty) out of the audio, transcribe it on its own, and **insert only the new words that don't
     overlap existing words** (never replace existing words: that loses and duplicates words);
   - **a stretched word:** a single word lasting > 1.5 s. Measure how much voice is inside it. Under
     ~0.3 s of voice → it was stretched over a pause: just move its start to the last silence→voice
     onset before its end. More voice than that → treat the extra voiced part as a hole (above).
   - At most 3 rounds. A stretch Whisper still can't transcribe (a hum, a mic test, a mumble) is fine
     if it falls inside a part you'll remove anyway; if it's inside a line you keep, note its time in
     the cut log as "check by ear".
   Save the result as `words_raw.json` and note in the cut log how many holes and stretched words
   were fixed.
   Then make a readable version for yourself: one line per sentence-ish chunk with its first word
   index and start time, every gap between words longer than 0.5 s marked `[pause 1.3s]`. Read slowly:
   restarts often hide inside one "sentence".

### C. Decide what stays (the editor's judgement)
5. Read the whole transcript as an editor and decide, by word index, the spans to **keep**:
   - **Retakes:** when a line (or part of it) is said more than once, keep the **last complete** take.
     Signs: the same words repeated, a sentence abandoned midway then restarted, "sorry", "let me
     redo that", "okay", a long pause then the same idea again.
   - **False starts and stumbles:** "I think the the best", "so what you, what you do". Keep the clean
     version.
   - **Fillers:** "um", "uh", "erm" go when separable. Keep "like/you know/I mean" if they're part of
     how the person talks and cutting them would chop the sentence.
   - **Off-take talk:** anything not meant for the video (talking to someone off camera, "is this
     recording?").
   - Make sure the kept spans read as a complete, logical script from start to end. If removing a
     retake leaves a sentence without its beginning, keep the take that is complete.
   Write `02-rough-cut/decisions.json`: kept spans `[first_word, last_word]` with a note each, and the
   removed spans with a reason.

### D. Find the exact cut points in the audio
6. Compute a short-time energy envelope of `source.wav` (10 ms hop, 20 ms window, in dB). Set the
   speech reference = the 95th percentile of energy during words. A frame is "voiced" when it is within
   ~35 dB of that reference (adjust for this recording: a noisy room needs a smaller range). Every
   threshold is relative to the speech level, never absolute.
7. For each kept span:
   - **Cut-in:** search from ~150 ms before the first word's transcript start to ~100 ms after it for
     the start of the word: the first **sustained** voiced run (at least ~60 ms above the threshold)
     that reaches within ~20 dB of the speech reference. Lip smacks, clicks and breaths are short or
     quieter: skip them. If no such run is in the window (the transcript time was early), keep looking
     up to ~0.6 s later. A soft consonant attack just before that run (a quiet "k", "t" or "p" burst,
     or an "s"/"f"/"h" hiss, within ~60 ms) belongs to the word, **but only if the word starts with
     that consonant**: before a word starting with a vowel, anything before the voiced run is a smack. A fricative ("s", "f", "sh", "h": energy concentrated above ~4 kHz) is part
     of the word: start there. Breaths (broadband, quieter, before the word) are not. Cut-in = that
     onset − 1 frame (33 ms), then snapped to the 1/30 s grid.
   - **Cut-out:** from the last word's transcript end, follow the energy until it stays below the
     voiced threshold for 60 ms: that's the end of the release. Cut-out = that point + 2 frames, snapped
     to the grid. Don't run into the next breath.
8. **Pauses inside kept spans:** wherever the energy stays below the threshold for **≥ 260 ms**
   between two words, split the span there: the first part ends at the release + 2 frames, the second
   starts 1 frame before the next onset. Shorter pauses stay. A piece left with no transcribed word in
   it (a breath or click between two pauses) is dropped.
   - Exception: a reading pause (before a quote or text they read aloud, ~0.7 s) only if the plan will
     show their face while reading. At this stage keep it and list it in the cut log as "reading pause
     kept; stage 3 decides".
9. **Rescue clipped endings (run once):** for every cut-out, if a sound louder than ~20 dB below the
   speech reference (or a hissy high-frequency sound louder than ~30 dB below) starts within 80 ms
   after **the cut point** (not after the release), extend the cut-out to that sound's end + 2 frames. Mirror rule for cut-ins: a sound within
   80 ms before the cut-in that's part of the word → start 1 frame before it. Never rescue sounds
   from inside a removed retake. Don't run this twice.
10. **The last line:** keep ~0.8 s of the real take after the last word. The fade to silence starts
   only **after the last word's release** (never dim the last word), lasting the rest of the tail. If
   the recording ends sooner than 0.8 s after the last word, keep what there is, and when rendering
   (step 12) extend the end by holding the last frame with silence until the tail reaches 0.8 s.
11. Write `keep.json` (format in `guides/file-formats.md`), segments in order. Expected result: the cut
   is 25–45% shorter than the raw for a typical recording. A recording with many retakes of short lines
   can lose far more (70–80%): that's correct, just explain it in the cut log so the person knows
   nothing broke.

### E. Render the cut
12. Render `02-rough-cut/cut.mp4` from `keep.json`. **For long recordings (cut over ~3 minutes),
   render each segment to its own small file in `02-rough-cut/_segments/` (named by its in/out times)
   and join them with the concat demuxer: a later fix then re-renders only the segments it changed,
   not the whole video.** For each segment, trim picture and audio at the
   same frame-exact times; scale to 1920×1080 (keep the aspect ratio, `lanczos`); 30 fps constant;
   add a 4–5 ms audio fade at both ends of every segment so joins don't click; concatenate. Trim by
   **time** (`trim=start=…:end=…`), not by frame index: a constant-frame-rate copy's video can start a
   frame after its audio. (ffmpeg
   `trim`/`atrim` + `setpts`/`asetpts` + `concat` in one `filter_complex`; with more than ~100 segments,
   render in batches of 50 into intermediate files with a high quality setting, e.g. `-crf 12`, then
   join them with the concat demuxer.) Encode H.264 CRF 16, AAC 320k. Write `cut_voice.wav` (48 kHz,
   uncompressed) **from the same filter graph's PCM output, not by decoding the AAC** (AAC adds a few
   ms of padding), and trim/pad it to exactly frames × 1600 samples (48 000 / 30).
   Write `cut.mp4` and `cut_voice.wav` under temporary names and rename them only when both are complete,
   so an interrupted render never leaves a file that looks finished.
13. Check: the cut's duration = the sum of segment lengths (±1 frame), and `cut_voice.wav` has exactly
   frames × 1600 samples.

### F. Clean-up passes on the cut (measure the result, not the plan)
14. **Leftover pauses:** measure silent runs ≥ 260 ms in `cut_voice.wav` (same relative threshold).
    Any that aren't deliberate (reading pause, last-line tail, demo moment) → adjust `keep.json` and
    re-render. **Versions:** before re-rendering, move the old files into `02-rough-cut/_versions/`
    (`cut_v1.mp4`, `cut_voice_v1.wav`, `keep_v1.json`…) and write the new ones under the normal names
    (`cut.mp4`, `keep.json`): later stages always read the normal names, and the person sees one clean
    set of files.
15. **Dead frames at cut-ins:** at every join, the first **sustained** voice (the step 7 definition)
    must start within 2 frames. A breath, smack or click before it counts as dead air. Joins that start
    on a fricative are correct.
16. **Mouth clicks:** inside every kept pause of 150 ms or more, ignoring the first and last 40 ms
    (that's the end/start of a word fading), look for short (< 30 ms) transients that come within
    ~35 dB of the speech level **and stick out at least ~10 dB above what's around them** (join pulses
    under 6 ms apart into one event: a run of them is vocal fry or a breath, not a click) (on gated audio the pause floor is digital silence, so "above the floor"
    means nothing). Mute real ones (silence that stretch, 5 ms ramps) in `cut_voice.wav` and the cut's
    audio. Keep the pause itself.
17. **Re-transcribe the cut** (`cut_voice.wav`, same settings) and build `words_cut.json`:
    **text from the kept raw words** (they're what was said, with your fixes), **times from the cut's
    transcription** (it's measured on the cut). Align the two word lists (Python `difflib` on lowercased
    words); for words that don't align, spread them across the matching stretch of the cut
    transcription. Then check:
    - a word in the cut's transcription with no kept word near it at a join = a leftover fragment of a
      dropped take → fix the cut and re-render;
    - a kept word with no voice under it at a join = you clipped it → fix;
    - small spelling differences ("mixing" vs "mixed in") are just Whisper disagreeing with itself,
      not a cutting problem.
18. **Fix the text** in `words_cut.json` for the screen: names, brands, product names, numbers
    (written the way they should appear on screen: "$1,500", "10x", "2-hour"), a capital letter at
    the start of each kept sentence (retakes often start mid-sentence in lowercase), and end
    punctuation. Keep the fixes in `02-rough-cut/fixes.json` so a re-cut re-applies them.
    **Ask early, in ONE message, at the end of this stage** (keep working while you wait):
    - names you truly can't infer, and how the person wants their own name shown on screen;
    - **every asset the words point to**: "take a look at this", "this clip", "here's the result",
      "this prompt", "my website": ask for the file or a screenshot. These moments are weak without
      the real thing, so ask clearly;
    - numbers you can't verify.
19. Write `02-rough-cut/cut.srt` (subtitles of the cut, for the person to read) and
    `reports/02-rough-cut.md` (the cut log, written last): raw length → cut length (and %), how many segments, retakes removed (list
    the lines), stumbles kept on purpose and why, reading pauses kept, anything you're unsure about with
    its timestamp in the cut.
20. Tell the person: "Watch `cut.mp4`. This is your video with the mistakes removed. If any cut
    sounds wrong, tell me the time and I'll fix it." Then continue (if running the full workflow).
