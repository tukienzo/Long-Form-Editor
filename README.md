# Long-Form Editing Workflow Pack for Claude Code

> **Edición de videos largos con Claude Code** · Por **Alex Carrera** ([EXPOSURE](https://www.skool.com/exposure-editors)) · Instagram [@alexmcarrera](https://www.instagram.com/alexmcarrera) · YouTube [@alexcarrera-ia](https://www.youtube.com/@alexcarrera-ia)
> Este repositorio es parte del módulo **Contenido con IA** del school de EXPOSURE. Las instrucciones de abajo están en inglés; la guía paso a paso en español está en el school.


Turn a raw talking-head recording into a finished long-form YouTube edit **in your own editing
style**, with Claude Code doing the editing.

You record yourself talking to the camera, drop the file in a folder, and paste one prompt. Claude Code:

- cuts out the pauses, retakes, stumbles and dead air;
- writes word-by-word captions and adds smooth zooms on your face;
- plans and builds animated graphics (numbers, lists, steps, comparisons, titles) timed to your words;
- adds background music and sound effects that follow the mood of each section;
- masters the sound to YouTube's loudness and exports a 1080p video;
- checks its own work, then takes your change requests in plain words.

And first, it builds **your own editing style** from one YouTube video you love: it studies the
reference like an editor (colours, fonts, captions, graphics, motion, pacing, sound), writes your style
guide, and proves it with test frames next to the reference.

**There is no code in this repository.** It's a pack of plain-language instructions. Claude Code reads
them, installs what it needs, and writes its own editing tools on your computer.

---

## What you need

- **A Claude plan with Claude Code** (desktop app or terminal). Pro works for building your style and
  short videos; Max is recommended for 10–20 minute videos. See "Which Claude plan do I need?" in
  [`START-HERE.md`](START-HERE.md) for real numbers from testing.
- **A computer** with free disk space of about 10× your recording's size. Windows, Mac or Linux.
- **Your recording**: you talking to the camera, with your voice on it.
- **One style reference**: a YouTube video whose editing you love (or screenshots, or your brand PDF).
- **Internet** for setup, your reference and music.
- Optional: an Epidemic Sound subscription. Without one, Claude gets free music automatically (you
  paste a short credit line into your video description).

Claude installs the rest for you, free: ffmpeg, Python with Whisper (transcription), Node.js and
Remotion (renders the graphics), yt-dlp (downloads your style reference).

## How to start

1. Download this repository (green **Code** button → **Download ZIP**) and unzip it into an empty
   folder, e.g. `Documents/Video Editing`.
2. Open that folder in Claude Code.
3. **Set up** (once):
   ```
   Set up this folder for editing. Read prompts/00-setup.md and follow it.
   ```
4. **Build your style** (once):
   ```
   Build my own editing style from this reference. Read prompts/BUILD-MY-STYLE.md and follow it.
   Reference: <paste a YouTube link>
   Name it: my-style
   ```
5. **Edit**: put your recording in the `input` folder, then:
   ```
   Edit my video from start to finish. Read CLAUDE.md and prompts/RUN-ALL.md, then run every stage in order without stopping unless a stage tells you to stop.
   ```
6. **Ask for changes** in plain words, with times from the video:
   ```
   Here are my changes. Read prompts/09-fix-round.md and follow it.
   1. 0:42 – the caption says "cloud", it should be "Claude"
   ```

If it stops (usage limit, closed laptop), open Claude Code in the same folder and paste:
```
Continue the edit of my video. Read CLAUDE.md and prompts/RUN-ALL.md and carry on from where it stopped.
```

The full beginner guide, with times and the plan section, is [`START-HERE.md`](START-HERE.md).

## What's inside

```
START-HERE.md        the beginner guide
CLAUDE.md            the rules Claude follows in this folder (it loads automatically)
prompts/             one prompt per editing stage, plus RUN-ALL and BUILD-MY-STYLE
guides/              the editing rules, file formats, music sources, troubleshooting
styles/starter/      the fallback style, for when you don't have a reference yet
```

## Good to know

- Your edits are **inspired by** your reference, never a copy: no logos, names, characters or paid
  fonts. Only fonts that are free for commercial use.
- Claude never changes your original recording. Every version is kept.
- Free music from the automatic route needs a credit line in your video description; Claude writes it
  for you.
- Claude writes the editing code fresh on each computer, so results vary a little between runs; the
  rules, checks and your style keep them consistent. Your second video is faster: Claude reuses the
  tools it wrote.
