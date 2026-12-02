# Stage 1: Audio check

**What it does:** measures your voice recording before anything is cut: background noise, clipping
(distortion from recording too loud), loudness. A bad recording found now costs a minute; found after
the edit it costs a day.
**Time:** 1–3 minutes.
**You get:** pass or fail, in plain words. If it fails, Claude stops and gives you your options.

## Paste this

```
Run the audio check on my video in the input folder. Read prompts/01-audio-check.md and follow it.
```

---

## Instructions for Claude

Read `tools/ENVIRONMENT.md` and `guides/editing-rules.md` §1 first.

1. Find the video: the file the person named, or the only/newest video in `input/`. If there are
   several and they didn't say, take the newest and say which one you took. Create
   `projects/<video-name>/` and its sub-folders.
2. Probe it (ffprobe): duration, resolution, frame rate, rotation, audio streams and channels. Note
   anything unusual: variable frame rate (common on phones; VFR = `avg_frame_rate` differs from
   `r_frame_rate`, or the video packets' durations aren't all equal), rotation metadata, a 4K or vertical source,
   no audio, several audio streams (pick the one with speech; say which).
   - **Sound/picture sync (measure it, every recording over ~3 minutes):** a camera's audio clock can
     run slightly fast or slow, or a file joined from takes can carry timestamp overlaps, and the voice
     drifts out of sync with the lips by up to a second over 10 minutes. Packet-duration checks can
     miss it, so **measure lip sync directly**: at the start, middle and end (30 s windows), track how
     open the mouth is per frame (face detector → the mouth region's brightness/edge change frame to
     frame) and cross-correlate it with the voice's loudness envelope; the best-matching offset is the
     sync error at that point. Do this for both ways of reading the audio (following its timestamps, and
     decoding straight through ignoring them). Use whichever stays within ±1 frame at all three points;
     if neither does, time-stretch the audio to the measured drift (`atempo`/resampling, keeping pitch)
     and re-measure. Record the method and the three offsets in `audio-check.json` (`sync`). Write it as
     `tools/sync_check.py`.
   - **Mono voice on one stereo channel** (one side silent) is common with USB mics: detect it and use
     the channel that has the voice from now on.
3. Extract the audio to `01-audio-check/raw_audio.wav` (48 kHz, uncompressed). Measure:
   - **SNR** (speech level vs noise floor): split into 50 ms windows; the noise floor = the 10th
     percentile of window levels in the quiet parts, speech = the 90th percentile; report median SNR per
     ~30 s block and the worst block. ≥ 40 dB good, 30–40 OK, < 30 problem.
   - **Peaks and clipping:** sample peak in dBFS and the number of samples at or within 0.1 dB of full
     scale. More than a handful of clipped samples in speech = problem.
   - **Integrated loudness** (LUFS, ffmpeg `ebur128` or pyloudnorm) and the gain the final master will
     need to reach −14 LUFS.
   - **Hum or buzz:** a strong steady peak at 50/60 Hz or their multiples in the quiet parts (on gated
     audio, use the quiet frames that aren't digital silence).
   - **Echo/room (a note, not a stop on its own):** use 10 ms frames. Find real pauses (≥ 0.4 s where
     the level stays ~35 dB under the speech reference). For each pause, measure the time from the last
     frame within 15 dB of speech level to the first frame 40 dB under it. Median under ~0.2 s = dry;
     0.2–0.4 s = some room sound (note it); over ~0.5 s = heavy echo. Don't measure "time to reach the
     noise floor": on gated or denoised audio the floor is digital silence and that number is
     meaningless.
   - **Already-processed audio:** if a sizeable share of the samples (say 5%+) is exact digital
     silence, or SNR comes out above ~65 dB, the recording was noise-gated or "AI-enhanced" before it
     reached you. Then compute SNR only on non-silent frames (otherwise the numbers are absurd), and
     check for chopped endings: the level ~30 ms before each point where the gate closes should already
     be far (~40 dB+) under the speech level; if words are still loud when the gate shuts, endings are
     being chopped. That's a pass, but
     note it: listen-equivalent check for chopped word endings (gating artefacts), and in stage 2 every
     threshold must be relative to the speech level, never to the floor.
4. Listen-equivalent check: pick 3 short windows (start, middle, end, ~3 s each): no dropouts (a
   sudden fall far below the pause level with voice on both sides within ~30 ms; on gated audio the
   gate's silences between words are not dropouts); for stereo, compare left and right
   (correlation ≈ 1.0 = the same mono voice on both sides, normal; a delayed copy = two mics
   doubling the voice).
5. Write `01-audio-check/audio-check.json` (format in `guides/file-formats.md`) and
   `reports/01-audio-check.md`.
6. **Verdict:**
   - **Pass:** say so in one line with the key numbers in plain words ("your voice is clean: very little
     background noise, no distortion") and continue to the next stage if running the full workflow.
   - **Fail** (SNR < 30 dB, real clipping in speech, strong hum, or heavy echo over ~0.5 s by the
     recipe above): **stop**. Before stopping, double-check a fail by looking at the numbers for 2–3
     specific moments: a false fail tells a beginner to re-record a good video. Tell the person
     what's wrong in plain words, then their options:
     1. re-record (best; tips: mic close to the mouth, a quieter room, soft furnishings, turn off fans);
     2. repair: light noise reduction / hum removal (ffmpeg `afftdn`, `highpass`, notch filters), or an
        AI speech enhancer at 40–65% strength (never 100%). Make a 20 s A/B: original, option A,
        option B, as three files they can play, and let them choose.
     3. continue anyway (the edit will carry the audio problem).
     Repairs are applied after the rough cut (stage 2), to the cut voice, so no work is wasted.
