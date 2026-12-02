# Start here: edit a long-form YouTube video with Claude Code

This pack turns a raw talking-head recording (you, talking to the camera) into a finished long-form
YouTube edit **in your own editing style**: mistakes and pauses cut, captions, smooth zooms on your
face, animated graphics, background music, sound effects, and YouTube-ready loudness. Claude Code does
the editing. You record, paste a prompt, and review.

There's no software of ours to install. The pack is plain-language instructions. Claude Code reads them
and writes and installs whatever it needs on your computer.

**The order:** 1. set up (once) → 2. build your style from a video you love (once) → 3. edit your
video → 4. ask for changes.

---

## What you need

| You need | Notes |
|---|---|
| **A Claude plan with Claude Code** | Pro works for building your style and short videos. **Max is recommended** for 10–20 minute videos. See "Which Claude plan do I need?" below for real numbers. |
| **Claude Code** | The desktop app (Code tab) or the terminal version. Windows, Mac or Linux. |
| **A computer with free space** | About 10× your raw video's size free (a 2 GB recording → ~20 GB). Any laptop from the last ~6 years works; a faster one renders faster. |
| **Your recording** | One video file of you talking to camera (MP4/MOV), with your voice on it. A separate mic is better than the camera's built-in mic. |
| **A style reference** | One YouTube video whose editing you love (or 6–15 screenshots of it, or your brand guidelines PDF). |
| **Internet** | For setup, your style reference, and music. |
| **Optional: Epidemic Sound** | If you have it, Claude uses it for music. If not, Claude gets free music automatically (you paste a short credit line into your YouTube description). |

**What Claude installs for you** (free, the first time, ~5–20 minutes): ffmpeg (video/audio
processing), Python with a few packages (transcription with Whisper, measuring audio), Node.js and
Remotion (renders the graphics as video), yt-dlp (downloads your style reference). You don't need to
know what these are. If Windows asks "Do you want to allow this app to make changes?", click Yes:
that's the installer.

---

## 1. Set up (once per computer, 5–20 minutes)

1. **Make a new empty folder** for your editing, e.g. `Documents\Video Editing`.
2. **Copy everything from this pack into it** (this file, `CLAUDE.md`, and the `prompts`, `guides`
   and `styles` folders).
3. **Open the folder in Claude Code.** (Desktop app: choose the folder when you start a session.
   Terminal: `cd` into it and type `claude`.)
4. Paste:
   ```
   Set up this folder for editing. Read prompts/00-setup.md and follow it.
   ```
   Approve the install steps Claude asks about. It creates an `input` folder.

## 2. Build your style (once, 20–40 minutes)

Your videos should look like *you*, not like a template. Pick ONE reference: a YouTube video whose
editing you love (talking to camera with on-screen graphics, ideally 5–20 minutes, a link to one
video, not a channel). Paste:

```
Build my own editing style from this reference. Read prompts/BUILD-MY-STYLE.md and follow it.
Reference: <paste the YouTube link>
Name it: my-style
```

Or use 6–15 screenshots (put them in `input/style-reference/` and write
`Reference: the screenshots in input/style-reference`), or your brand guidelines PDF there.

Claude studies the reference like an editor (colours, fonts, captions, graphics, motion, pacing,
sound), writes your style guide, renders test frames **next to the reference** so you can see it
matches, and switches your workflow to it. Your style is inspired by the reference, never a copy: no
logos, names, characters or paid fonts.

## 3. Edit your video (about 1 hour for a short test; see the plan section for long videos)

1. **Put your raw recording in the `input` folder.** For your very first try, use a short recording
   (3–5 minutes of you actually explaining something) so you see the whole process quickly. If you
   said each line many times, the rough cut removes the repeats: a 3-minute recording can become a
   1-minute video.
2. Paste:
   ```
   Edit my video from start to finish. Read CLAUDE.md and prompts/RUN-ALL.md, then run every stage in order without stopping unless a stage tells you to stop.
   ```
   Optionally add one line of context: the video's title, your name as it should appear on screen,
   the spelling of your brand. If you show or mention something ("take a look at this clip"), put
   that file or a screenshot of it in `input` too. **If your video talks about something on your
   screen** ("over here you can see…"), record your screen at the same time and put that recording in
   `input` with your camera file: Claude can only show what it has.
3. **Wait.** Claude posts one line after each stage. It only stops if your audio has a real problem,
   or to ask (once) for something only you have, like a screenshot of something you mention.
4. **Watch the result:** `projects/<your video>/06-final/<name> - FINAL.mp4`. Claude also tells you
   the 3 spots to look at first.

**Skipped step 2?** You can do both in one go: add `Reference: <YouTube link>` on a new line under
the edit prompt, and Claude builds your style first, then edits.

**No reference yet?** The edit runs in the **Starter** style that comes with the pack (bold colour
fields in cobalt and ink, big type, word-by-word captions). It looks finished, but it's generic:
build your own style as soon as you can, then re-edit:

```
Re-edit my last video in my new style. Keep the rough cut. Read prompts/RUN-ALL.md and run stages 3 to 8.
```

## 4. Ask for changes

Watch the video, then paste:

```
Here are my changes. Read prompts/09-fix-round.md and follow it.

1. 0:42 – the caption says "cloud", it should be "Claude"
2. 1:15 – this graphic comes in too late
3. everywhere – make the music a bit quieter
```

Use the time from your video player. Any words are fine ("this part feels slow", "make the number
bigger"). Claude fixes everything, makes a new version, and shows you a table of exactly what it did
for each note. Sound-only changes (music, volume) take a few minutes; picture changes need a re-render.

## If it stops

You closed the laptop, the power went out, or you hit your Claude usage limit: nothing is lost. Every
stage saves its work. Open Claude Code in the same folder (a new session is fine) and paste:

```
Continue the edit of my video. Read CLAUDE.md and prompts/RUN-ALL.md and carry on from where it stopped.
```

---

## Which Claude plan do I need?

Honest numbers from testing this pack (Windows laptop, Intel i5, no usable GPU). "Tokens" are how
Claude's usage is counted: everything Claude reads and writes.

| What | Real time | Claude usage (tokens) |
|---|---|---|
| Building your style (once) | 35–45 min | about 330k–420k |
| A short test: 2–3 min recording → ~1 min video, first edit ever | about 1 hour | about 680k |
| Re-editing that short video in another style | 25–50 min | about 280k–450k |
| A long edit: 9 min recording → 5 min video (39 graphics) | about 2 hours | about 1.07 million |
| A 10–20 minute video (estimated from the above, not measured) | about 3–6 hours | roughly 1.5–3 million |

**What this means for your plan:**
- **Pro** is enough to build your style and to edit short videos, but a long edit uses far more than
  one Pro usage window. Expect a 10–20 minute video to stop at the usage limit several times. That's
  OK: nothing is lost, you just continue later (below). It will take a day or two of resets.
- **Max** is recommended for 10–20 minute videos: its much higher limits usually let a long edit run
  in one sitting, or with one pause.
- Claude's usage limits reset every few hours (with a weekly cap on top), and Anthropic adjusts them
  over time, so treat the numbers above as a guide. Your second video costs less: Claude reuses the
  tools it wrote for the first one.

**How a Pro user finishes an edit after hitting the limit:**
1. When Claude Code says you've reached your usage limit, stop. It tells you when the limit resets.
   Everything finished so far is saved in your folder.
2. After the reset time, open Claude Code in the same folder (a new session is fine).
3. Paste:
   ```
   Continue the edit of my video. Read CLAUDE.md and prompts/RUN-ALL.md and carry on from where it stopped.
   ```
4. Claude finds the first unfinished stage (the first one without its report in
   `projects/<video>/reports/`), redoes only the part that was interrupted, and carries on.
5. Repeat until the finished video is in `projects/<video>/06-final/`.

Tip: start a long edit right after your limit resets, so the slow stages (graphics and rendering) get
a full window.

---

## Running one stage at a time

You can also run the stages one by one (useful to learn, or to redo just one part). Each file in
`prompts/` starts with the prompt to paste:

| # | Stage | What you get |
|---|---|---|
| 0 | `00-setup.md` | tools installed (once) |
| – | `BUILD-MY-STYLE.md` | your own style (once per style) |
| 1 | `01-audio-check.md` | pass/fail on your voice recording |
| 2 | `02-rough-cut.md` | you, with no mistakes or pauses |
| 3 | `03-edit-plan.md` | what's on screen, line by line |
| 4 | `04-captions-and-push-ins.md` | captions + zooms on your face |
| 5 | `05-animations.md` | all graphics, the full picture |
| 6 | `06-music-and-sound.md` | music and sound effects |
| 7 | `07-master-and-export.md` | the final file at YouTube loudness |
| 8 | `08-quality-check.md` | a checked video + what to watch first |
| 9 | `09-fix-round.md` | your changes, done |

Real times from testing (Windows laptop, Intel i5, no GPU):

| Stage | Short test (52 s video) | Long test (5:18 video) |
|---|---|---|
| 0 Setup (tools already installed) | 1.5 min | 1.5 min |
| 1 Audio check | 2 min | 1.5 min |
| 2 Rough cut | 17 min | 31 min |
| 3 Edit plan | 6 min | 7 min |
| 4 Captions and push-ins | 17 min | 12 min |
| 5 Animations (incl. the full render) | 15 min | 36 min (render 13 min) |
| 6 Music and sound | 4 min | 13 min |
| 7 Master and export | 2 min | 13 min |
| 8 Quality check | 4 min | 8 min |
| **Total** | **about 70 min** | **about 2 hours** |

Installing the tools on a fresh computer adds 5–20 minutes once. Rendering is the part that grows most
with video length (about 2–4× the video's length).

---

## Where things are

```
your editing folder/
  START-HERE.md       ← this guide
  CLAUDE.md           ← the rules Claude follows (it reads this automatically)
  prompts/            ← the prompts for each stage
  guides/             ← the editing rules, music sources, troubleshooting
  styles/             ← your styles (the ones you build, and the starter)
  input/              ← put raw recordings here (Claude never changes them)
  projects/<video>/   ← everything Claude makes for a video, including 06-final/
  tools/              ← scripts Claude writes and reuses (the 2nd video is faster)
  library/            ← music and sound effects
```

## If something goes wrong

Tell Claude what happened in plain words ("the render stopped", "there's no sound"). It checks
`guides/troubleshooting.md` and fixes it.
