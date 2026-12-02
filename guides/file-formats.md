# File formats shared between stages

Stages hand work to each other through these files. Keep to these shapes so any stage can be re-run
on its own, in a new session, weeks later. All times are in **seconds** (decimals) unless the name
ends in `_f` (frames at 30 fps). All JSON is UTF-8.

`P` below means `projects/<video-name>/`.

## `P/01-audio-check/audio-check.json`
```json
{ "source": "input/My Video.mp4", "duration": 742.3,
  "video": {"width": 1920, "height": 1080, "fps": 29.97, "rotation": 0},
  "audio": {"sample_rate": 48000, "channels": 2, "voice_channel": "both"},
  "vfr": false, "preprocessed": false,
  "snr_db_median": 47.2, "snr_db_worst": 38.0, "peak_dbfs": -6.1, "clipped_samples": 0,
  "integrated_lufs": -27.4, "gain_needed_db": 13.4, "echo_tail_s": 0.12,
  "verdict": "pass", "problems": [], "notes": [] }
```
`voice_channel`: `"both"`, `"left"` or `"right"` (stage 2 extracts this one). `vfr`: variable frame
rate. `preprocessed`: the audio was gated/denoised before you got it.

## `P/02-rough-cut/words_raw.json` (the transcript of the raw recording)
```json
{ "language": "en", "model": "faster-whisper small",
  "words": [ {"i": 0, "w": "Take", "start": 1.02, "end": 1.21, "p": 0.98}, ... ] }
```
`p` = the transcriber's confidence (0–1). Keep punctuation attached to the word as the transcriber
gives it.

## `P/02-rough-cut/keep.json` (the cut decision list)
```json
{ "source": "input/My Video.mp4", "fps": 30,
  "segments": [ {"id": 1, "in": 1.000, "out": 4.433, "first_word": 0, "last_word": 11,
                 "note": "take 2 of the opening line"} ],
  "removed": [ {"from": 4.433, "to": 6.900, "why": "pause 2.47 s"},
               {"from": 6.900, "to": 9.800, "why": "retake: abandoned first try of line 3"} ],
  "kept_on_purpose": [ {"at": 51.2, "what": "small stutter, no clean cut point"} ] }
```
`in`/`out` are times in the RAW file, snapped to the frame grid (multiples of 1/30 s).
`segments` are in playback order and never overlap.

## `P/02-rough-cut/words_cut.json` (the transcript on the CUT timeline)
Same shape as `words_raw.json`, but times are on the cut video, every word from a removed range is
gone, and corrected spellings are applied. Add `"seg": <segment id>` to each word. Stages 3–8 use only
this file for word times.

## `P/02-rough-cut/cut.mp4`, `cut_voice.wav`
`cut.mp4`: the rough cut, 1920×1080, 30 fps (constant), with audio. `cut_voice.wav`: its audio alone,
48 kHz, mono or stereo, uncompressed. The picture and the WAV are the same length to the frame.

## `P/03-plan/plan.json` (the edit plan)
```json
{ "video": "my-video", "style": "starter", "fps": 30, "duration_f": 12345,
  "chapters": [ {"id": "intro", "title": "Intro", "start_f": 0},
                {"id": "ch1", "title": "Why most people fail", "start_f": 1410} ],
  "beats": [
    { "id": "B01", "kind": "face", "start_f": 0, "end_f": 64,
      "words": "Take a look at this.", "pushin": {"from": 1.00, "to": 1.09},
      "captions": true },
    { "id": "B02", "kind": "graphic", "type": "stat", "start_f": 64, "end_f": 170,
      "words": "this clip took two minutes to make",
      "content": {"value": "2", "unit": "minutes", "label": "to make this clip"},
      "reveals": [ {"element": "value", "word_i": 12, "at_f": 88} ],
      "job": "value", "chapter_open": false },
    ...
  ],
  "sfx": [ {"at_f": 1410, "kind": "chapter_hit"} ],
  "asset_requests": [ {"what": "the finished clip you mention at 0:01", "why": "the hook shows it",
                       "beat": "B02", "status": "asked"} ],
  "caption_breaks_before": [ 57, 112 ] }
```
`pushin` on a face beat is `{"from": 1.00, "to": 1.08}`. `caption_breaks_before`: word indices where a
caption chunk must start (manual overrides; usually empty).
Rules: beats cover the whole video with no gaps and no overlaps (`end_f` of one = `start_f` of the
next). `kind` is `face` (the person on camera, with captions and maybe a push-in), `graphic` (a
full-screen graphic from the style's graphics menu), or `split` (face and a graphic side by side, if
the style has it). `type` is one of the style's graphic types. `reveals` list every element that must
land on a word, with the word index from `words_cut.json` and the frame it appears.

## `P/03-plan/faces.json` (measured face positions)
```json
{ "frame_size": [1920, 1080],
  "samples": [ {"t": 0.5, "cx": 0.49, "cy": 0.36, "h": 0.31}, ... ] }
```
`cx`, `cy` = face centre as a fraction of width/height; `h` = face height as a fraction of frame
height. Sample every 0.5 s on the cut video.

## `P/04-build/` (the Remotion project)
A Remotion project (Remotion = a free tool that turns React code into video frames). `src/` holds the
code, `public/` holds `cut.mp4` and any images, `out/picture.mp4` is the rendered picture **without
sound**. Graphics read `plan.json` and the style's `theme.json`.

## `P/05-sound/`
- `music_plan.json`: per section: track file, start offset in the track, level, loop points, fades.
- `stem.wav`: everything that isn't the voice (music + sound effects), exactly the video's length,
  48 kHz stereo.
- `sound-report.md`: which tracks, why, the measured voice-to-music gap per section, credits.

## `P/06-final/`
- `voice_final.wav`, `master.wav`, and `<Video name> - FINAL.mp4` (picture + master).
- `credits.txt`: the exact text to paste in the YouTube description for any music that requires
  credit.

## `styles/<style>/theme.json`
See `styles/README.md`.
