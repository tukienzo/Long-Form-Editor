# Troubleshooting

Known problems and their fixes. Claude adds to this file whenever it solves something new.

## Setup
- **A tool was just installed but the command is "not found"** (Windows): the current terminal doesn't
  see new installs yet. Claude can call the tool by its full path for now; restarting Claude Code fixes
  it for good.
- **`pip` says scripts are not on PATH:** run them as `python -m <tool>` (e.g. `python -m yt_dlp`).
- **Windows: `python` or `python3` opens the Microsoft Store / says "Python was not found":** that's a
  placeholder, not Python. Use `python` or `py` (whichever setup recorded), never `python3` on Windows.
  If neither works, install Python with `winget install --id Python.Python.3.12 -e`.
- **faster-whisper: `open() got an unexpected keyword argument 'metadata_errors'`:** a faster-whisper /
  PyAV version clash in its audio decoder. Decode the audio with ffmpeg into a 16 kHz mono float32 numpy
  array and pass the array to `transcribe()` instead of a file path.
- **GPU transcription: `cublas64_12.dll is not found`** (or any CUDA error): the GPU loads the model
  but can't run it. Use the CPU (`device="cpu", compute_type="int8"`); don't try to repair CUDA.

## Long recordings
- **Sound slowly drifts out of sync on a long recording** (the lips and the voice drift apart by up
  to a second over 10 minutes): the audio clock runs slightly fast/slow, or the file has timestamp
  overlaps. Which way of reading the audio is right depends on the file: in testing, one recording
  was in sync decoded straight through and another only when following its timestamps. Measure lip sync
  at the start, middle and end both ways and use the one that stays within a frame (stage 1); if
  neither does, time-stretch the audio by the measured drift.
- **Every rough-cut fix re-renders the whole video:** render segments to separate files and join them
  (stage 2, step 12); only changed segments need re-rendering.
- **Checking 100+ stills one by one takes ages:** render them all in one call with a `Picks`
  composition (stage 5, step 6).
- **A check says "0 problems" but looked at nothing:** very long ffmpeg `select=eq(n,…)` filters can
  return no frames on Windows without an error. Extract in batches and always count what was checked.
- **Remotion says "8 hours remaining":** its first estimates are wrong; they settle after a minute.
  Real speed is about 2–4× the video's length.
- **Face tracking takes many minutes:** decode once sequentially instead of seeking per sample
  (stage 3, step 9).

## Transcription
- **Whisper skips a repeated take** and stretches one word over several seconds: you left
  `condition_on_previous_text` on. Turn it off and run the coverage check (stage 2, step 4).

## Style building
- **yt-dlp: "No supported JavaScript runtime could be found"** or missing formats: add
  `--js-runtimes node` to the command (YouTube needs a JavaScript runtime; Node is installed in setup).

## Rough cut
- **Words cut off at the end** ("work" instead of "works"): the end-rescue pass (stage 2, step 9)
  wasn't run, or the threshold is too strict for a noisy room. Re-run it once.
- **A stray word from a dropped retake at a join:** the transcript timed the retake late. Compare the
  cut's transcript with the kept words (stage 2, step 17) and move that cut-in.
- **Phone recordings drift out of sync:** they're variable frame rate. Always convert to constant
  30 fps first (stage 2, step 1).

## Rendering
- **Remotion render is very slow or runs out of memory:** lower `--concurrency` (e.g. 2), close other
  apps, or render in chunks with `--frames=a-b` and join them.
- **Fonts look wrong in the render:** the font wasn't loaded before the frame rendered. Load fonts at
  the top level (Google Fonts via `@remotion/google-fonts`), or wrap a local font load in
  `delayRender`/`continueRender`.
- **First render downloads a browser and fails offline:** Remotion needs internet once to fetch its
  headless browser.
- **Remotion packages complain about versions:** every `remotion` / `@remotion/*` package must be the
  exact same version.
- **Windows: Python can't run `npx`** ("file not found"): call `npx.cmd`.
- **A custom render/still script hangs** (using `@remotion/bundler` / `@remotion/renderer` directly):
  stop it and use the Remotion CLI instead (`npx remotion still`, `npx remotion render --sequence`).
- **Windows: ffmpeg `drawtext` crashes** (Fontconfig error) when labelling contact sheets: draw the
  labels with Pillow instead.
- **Writing code files through a Git Bash heredoc fails** (apostrophes or quotes in the code break
  it, even with `<<'EOF'`): write the file with Claude's file-writing tool instead, then run it.
- **Windows: a list written by Python breaks curl/bash loops** ("URL rejected: Malformed input"):
  Python wrote Windows line endings. Write files for bash with `newline="\n"`.
- **A tool named like a Python package breaks other tools** (e.g. `tools/coverage.py` crashing librosa):
  never name a script after a package (`coverage`, `json`, `numpy`, `test`…). `python -I` is not a fix
  (it also hides the user's installed packages); `python -P` is.
- **A second Remotion project (e.g. the style test) downloads the headless browser again:** copy
  `node_modules/.remotion/chrome-headless-shell/` from a project that has it, then
  `npx remotion browser ensure` confirms it instantly.
- **Grabbing a frame near the very end of a video writes nothing:** stay ~0.5 s before the end and
  skip frames that fail.
- **Two-tier captions split oddly:** limit each tier separately (its own words and characters), not
  the chunk as a whole.
- **Windows: Python crashes printing "→" or other symbols** (`cp1252` / `UnicodeEncodeError`): set
  `PYTHONIOENCODING=utf-8` or print plain ASCII.
- **The first Remotion render or still "hangs" for minutes:** it's downloading its headless browser.
  Run `npx remotion browser ensure` once in the background.

## Sound
- **Music gaps measure ~3 dB off:** the voice was measured as a mono file but plays on both channels
  of the stereo mix. Measure it in the same channel layout as the stem.
- **The final's true peak is over −1 dBTP after encoding:** AAC can add up to ~1.6 dB. Start the
  limiter at −2.0 dBTP.
- **pyloudnorm gives −inf:** the window is too short (≤ 400 ms). Use ffmpeg `ebur128` momentary or RMS.
- **Ticks and clicks too loud next to the voice:** a loudness meter under-reads very short sounds. Set
  cues shorter than ~100 ms by peak against the voice's peaks.
- **A music track leaves holes under the voice:** it's a stop-start track; 1 s loudness windows hide
  it. Check for drop-outs at 100 ms and pick another track.
- **Music sounds louder in one section:** level-ride that track and re-check the voice-to-music gap per
  section (stage 6, step 8–9).
- **The final is quieter than −14 LUFS:** the limiter took some loudness: run another master pass with
  the target shifted by the miss (stage 7, step 4).
