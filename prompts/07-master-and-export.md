# Stage 7: Master and export

**What it does:** balances your voice, adds the music and effects, sets the final loudness to YouTube's
standard (−14 LUFS, so you're neither quieter nor louder than other videos), and combines sound and
picture into the final file.
**Time:** 2–5 minutes.
**You get:** `<your video> - FINAL.mp4`, the file to upload.

## Paste this

```
Master and export my video. Read prompts/07-master-and-export.md and follow it.
```

---

## Instructions for Claude

Read `guides/editing-rules.md` §8. Inputs: `02-rough-cut/cut_voice.wav` (plus any repair from stage 1
or mutes from fix rounds), `05-sound/stem.wav`, `04-build/out/picture.mp4`. Work in
`projects/<video>/06-final/`. Write it as `tools/master.py` (arguments: voice, stem, target, output).

1. **Check lengths** first: voice, stem and picture must be the same length (±1 frame). If not, find
   out why (a later trim not applied to one of them) and fix it before mastering.
2. **Voice:** gentle compression (about 3:1 above ~−24 dBFS, attack ~10 ms, release ~150 ms), a
   high-pass at ~70 Hz to remove rumble, then **make-up gain so the voice's integrated loudness is the
   same as before compression** (otherwise the stage-6 music balance shifts). Nothing else unless stage 1
   asked for a repair. Save `voice_final.wav`.
3. **Mix:** voice + stem, keeping the balance set in stage 6 (apply the same gain to both if you
   change level).
4. **Loudness:** apply gain to reach −14 LUFS integrated, then a true-peak limiter with its ceiling at
   **−2.0 dBTP** (AAC encoding raises the true peak by anything from 0.1 to 1.6 dB depending on the
   material; −2.0 usually passes −1 dBTP on the MP4 first time, and if the MP4 measures well under −1,
   that's fine). Use 4× oversampled
   peak detection, or ffmpeg `alimiter` **with `latency=1`** after `aresample` to 192 kHz then back to
   48 kHz (without `latency=1`, alimiter delays the whole mix by its look-ahead and the sound ends up
   ~5 ms late). The limiter lowers loudness a little: re-measure and repeat with the target adjusted by
   the miss until within ±0.2 LU (usually 1–3 passes). Save `master.wav`.
   - Measure the limiter's gain reduction over time and list every moment it works harder than ~1 dB
     in the report. A few short voice peaks are normal. **Heavy** = more than 1.5 dB for longer than
     ~100 ms within 0.5 s after a sound effect: then that effect is too loud; lower it in stage 6. Heavy limiting right after a sound effect means that effect is too loud: go back
     to stage 6 and lower it.
5. **Combine:** picture video stream copied unchanged + the master encoded AAC 320 kbps, 48 kHz:
   `ffmpeg -i picture.mp4 -i master.wav -map 0:v -map 1:a -c:v copy -c:a aac -b:a 320k -shortest "<Video> - FINAL.mp4"`.
   Use the person's video title (or the raw file name) for the file name.
6. **Measure the final MP4** (not the WAV): `ffmpeg -i "<final>.mp4" -af ebur128=peak=true -f null -`.
   Integrated −14 LUFS ±0.2 and true peak ≤ −1 dBTP. If AAC pushed the peak over, lower the limiter
   ceiling by 0.5 dB and redo steps 4–6.
7. Also check the final's duration, resolution (1920×1080), frame rate (30) and that sound and picture
   start together (the first word's onset in the final matches `words_cut.json`).
8. Write `reports/07-master-and-export.md` (last) with the measured numbers. Keep `voice_final.wav`, `master.wav` and
   `picture.mp4`: an audio-only fix later is a remix + re-combine in minutes, without re-rendering.
