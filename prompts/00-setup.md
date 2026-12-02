# Stage 0: Setup (once per computer)

**What it does:** Claude checks which editing tools your computer has and installs the missing ones.
**Time:** 5–20 minutes the first time (mostly downloads). Seconds after that.
**You get:** a short "ready" report. You never have to open a terminal yourself.

## Paste this

```
Set up this folder for editing. Read prompts/00-setup.md and follow it.
```

---

## Instructions for Claude

1. Note the start time. Detect the operating system (Windows / macOS / Linux) and the shell you're in.
2. Create the folders from `CLAUDE.md` if missing: `input/`, `projects/`, `tools/`, `library/music/`,
   `library/sfx/`.
3. Check each tool. For each one missing, install it with the method for this OS. Prefer the
   official package manager; don't download installers from random sites.

| Tool | What it's for | Check | Install (Windows) | Install (macOS) |
|---|---|---|---|---|
| ffmpeg + ffprobe | cutting, measuring and encoding video and audio | `ffmpeg -version` | `winget install --id Gyan.FFmpeg -e` | `brew install ffmpeg` |
| Python 3.10+ | the measuring and cutting scripts | `python --version` (Windows) / `python3 --version` | `winget install --id Python.Python.3.12 -e` | `brew install python` |
| Node.js 18+ | Remotion, which renders the graphics | `node --version` | `winget install --id OpenJS.NodeJS.LTS -e` | `brew install node` |
| Python packages | transcription and measuring | `python -c "import faster_whisper, numpy, scipy, soundfile, pyloudnorm, cv2, PIL, librosa"` | `python -m pip install faster-whisper numpy scipy soundfile pyloudnorm opencv-python pillow librosa` | same with `python3` |
| yt-dlp (only for building a style from a YouTube link) | downloads a reference video to study | `python -m yt_dlp --version` (the bare `yt-dlp` command is often not on PATH after pip) | `python -m pip install yt-dlp` | same |

   - **Windows: never use `python3`.** On many PCs it opens a Microsoft Store placeholder ("Python was
     not found"). Use `python` (or `py`), and record which one works in `ENVIRONMENT.md`.

   - macOS without Homebrew: install Homebrew first (tell the person it may ask for their Mac
     password in the terminal window Claude Code shows, and that's expected).
   - After a `winget` install on Windows, the new tool may not be on the PATH of the current shell.
     Look for it in the usual folder (`%LOCALAPPDATA%\Microsoft\WinGet\Links`, `C:\Program Files\nodejs`,
     `%LOCALAPPDATA%\Programs\Python\Python312`) and call it by its full path for this session,
     or ask the person to restart Claude Code once.
   - If `pip` warns that scripts are "not on PATH", run them as `python -m <tool>` instead.
   - Remotion itself is installed per video in stage 5 (`npm install`); its first render also
     downloads a small headless browser (~100 MB). Nothing to do now.
4. Run a short smoke test that proves the chain really works, in `tools/_smoke/` (delete the test
   files afterwards; they're yours, not the person's):
   - make a 5 s colour video with a test tone using ffmpeg, and measure its loudness with ffmpeg's
     `ebur128` filter;
   - make a 3 s WAV of speech-like audio (or use any short speech you can generate, e.g. Windows
     `System.Speech` / macOS `say` to a WAV file) and **transcribe it for real** with faster-whisper,
     exactly the way stage 2 will (see 5). Loading the model is not enough: real problems only show
     up on the first transcription.
5. **Transcription setup** (faster-whisper; the `small` model is ≈ 500 MB, downloaded once and
   cached). Tell the person before a big download starts, with its size.
   - **Decode audio with ffmpeg, not faster-whisper's own decoder:** read the WAV with ffmpeg to a
     16 kHz mono float32 array and pass the numpy array to `model.transcribe()`. Some faster-whisper and
     PyAV version combinations crash on file paths (`open() got an unexpected keyword argument
     'metadata_errors'`); the array route always works.
   - **GPU:** if there's an NVIDIA GPU, try the smoke transcription with `device="cuda"`. Only if
     that transcription completes, record "GPU: yes". Any error (e.g. `cublas64_12.dll is not found`)
     → use CPU with `compute_type="int8"` and don't try to repair CUDA: it isn't worth a beginner's
     time. CPU is fine: a 10-minute recording transcribes in a few minutes with `small`.
   - Model choice for later stages: `small` on CPU, `medium` only when the GPU works. Don't download
     other models in the middle of an edit.
6. Check free disk space: an edit needs about 10× the raw file's size free. Warn if less.
7. Write `tools/ENVIRONMENT.md`: OS, versions of every tool, the exact command names that work in this
   shell (e.g. `python` vs `py`), the transcription settings that passed the smoke test (device,
   compute type, model, decode route), the pack version (top of `CHANGELOG.md`), any full paths you needed, and how long setup took (start and
   end time: the first project's `timings.md` copies it). Every later stage reads this first.
8. Tell the person in plain words: what was installed, that they're ready, and the next step:
   "Put your raw recording in the `input` folder and paste the prompt from `prompts/RUN-ALL.md`."
