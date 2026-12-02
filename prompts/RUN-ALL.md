# Run the whole edit with one prompt

**What it does:** runs every stage, from the audio check to the quality check, back to back, in your
own style. If you give it a reference and you haven't built a style yet, it builds your style first.
It only stops if your audio has a real problem or it needs something only you have.
**Time:** your first edit takes about an hour even for a 2–3 minute test recording, because Claude
writes its editing tools as it goes (in testing: 2:41 raw → 52 s video in 70 minutes). Later videos
reuse those tools. Building a style adds 20–40 minutes, once. Longer videos: see "Which Claude plan
do I need?" in `START-HERE.md` for real numbers. You can leave it running.
**You get:** the finished video in `projects/<video>/06-final/`, and a report.

Before you start: your raw recording is in the `input` folder, and you've run setup once
(`prompts/00-setup.md`, or just paste the prompt below: it runs setup first if it's needed).

## Paste this

If you have a reference (a YouTube video whose editing you love, screenshots in
`input/style-reference`, or your brand PDF there), and haven't built your style yet:

```
Edit my video from start to finish in my own style. Read CLAUDE.md and prompts/RUN-ALL.md, then run every stage in order without stopping unless a stage tells you to stop.
Reference: <YouTube link, or "the screenshots in input/style-reference", or "the PDF in input/style-reference">
```

If your style already exists (or you have no reference yet and want the starter style):

```
Edit my video from start to finish. Read CLAUDE.md and prompts/RUN-ALL.md, then run every stage in order without stopping unless a stage tells you to stop.
```

**If it stopped** (you closed the laptop, the power went out, you hit your usage limit), open Claude
Code in the same folder and paste:

```
Continue the edit of my video. Read CLAUDE.md and prompts/RUN-ALL.md and carry on from where it stopped.
```

Want to give Claude extra context? Add it after the prompt, for example:
`The video is called "How I Got My First Client". The main points are ... My name is spelled ...`

---

## Instructions for Claude

1. Read `CLAUDE.md`, `guides/editing-rules.md`, `guides/file-formats.md` and
   `guides/troubleshooting.md` (known problems on this kind of computer, so you don't hit them again).
2. If `tools/ENVIRONMENT.md` is missing, run `prompts/00-setup.md` first.
3. **The style comes first.** Read `styles/active-style.txt`.
   - If the person gave a reference and the active style is still `starter` (or the reference is
     new), run `prompts/BUILD-MY-STYLE.md` with that reference now, name the style `my-style` unless
     they named it, and switch to it. Tell them in one line that you're building their style first and
     roughly how long it takes. If the reference can't be used (download blocked, unreadable), say so in
     one line and continue with the active style; they can build their style later.
   - If they gave no reference, use the active style. If that's still `starter`, say in one line
     at the start: "I'm using the starter style. For your own look, give me a reference video and I'll
     build your style first."
   - Then read the active style (`styles/<style>/STYLE.md`, `theme.json`).
4. Then run each stage by reading its prompt file and following it fully, in this order:
   `01-audio-check` → `02-rough-cut` → `03-edit-plan` → `04-captions-and-push-ins` →
   `05-animations` → `06-music-and-sound` → `07-master-and-export` → `08-quality-check`.
   (Stages 1–2 don't depend on the style: when building the style, you may run them while the reference
   downloads.)
5. Don't stop between stages to ask for approval. Stop only where a stage says to (a failed audio
   check). Collect anything you need from the person (names you can't spell, real screenshots) into
   ONE message, send it as early as possible (end of stage 2 or 3), and keep working with the
   fallbacks while you wait.
6. Keep `projects/<video>/reports/timings.md` updated: each stage's start time, end time and duration,
   and what took longest. Use real clock times (`date` / `Get-Date`), not estimates. Copy the setup
   time from `tools/ENVIRONMENT.md` if setup ran in this session.
7. **Long jobs** (downloads, transcription, renders over ~2 minutes): run them in the background if
   your environment allows it, and tell the person first what's running and roughly how long it takes,
   so they never stare at a "frozen" Claude. Check progress every few minutes.
8. **If the session is interrupted** (power cut, closed laptop, usage limit), a new session continues
   from the files on disk: the first stage **without its report in `reports/`** is unfinished. Inside
   it, keep the JSON decisions that are complete (e.g. `keep.json`) and redo every media file that was
   being written (a video ffprobe can't read, "moov atom not found", or a file older than the JSON it
   was made from). Re-check reused tools in `tools/` against the current prompt files: if the pack was
   updated, the tools may follow older rules (`CHANGELOG.md` at the top of the pack says what changed
   in each version; `tools/ENVIRONMENT.md` records the version setup ran with). If the pack was updated after some stages finished,
   re-copy the data files the Remotion project uses (`04-build/src/data/`) from their sources and check
   the finished stages' outputs against any changed rule before continuing.
   Also re-check `input/` for assets the person dropped in since (answers to earlier questions) and
   remind them, in one line, of any still missing.
9. **Re-editing a video in another style** ("Re-edit my last video in my new style. Keep the rough
   cut… stages 3 to 8"): first move the previous edit's stage 3–8 outputs (`03-plan/`, `04-build/`,
   `05-sound/`, `06-final/`, their reports in `reports/`, `EDIT-REPORT.md` and any QC images) into
   `projects/<video>/previous-<old style>/` (keep `timings.md` in place and add the new stages under a
   "Re-edit in <style>" heading) so nothing is overwritten or deleted. Keep `02-rough-cut/`. You may
   reuse `03-plan/faces.json` (copy it back), and the Remotion project's `node_modules` (move the folder
   rather than reinstalling). Then run stages 3–8 fresh in the active style, from the style's own
   `STYLE.md`, `theme.json` and (if they exist) its components in
   `tools/remotion-template/src/graphics-<style>/`. The new final gets the style's name in its file
   name (`<Video> - <style> - FINAL.mp4`).
10. Between stages, post one short line in chat ("Stage 3 done: 14 graphics planned across 4
   chapters. Building captions next."), so the person can follow along.
11. At the end, write `projects/<video>/reports/EDIT-REPORT.md`, short:
   - status: where the final file is, its length (raw → cut → final), loudness;
   - look at these first (from QC);
   - decisions you made on your own (and the alternative, if they disagree);
   - music credits to paste into the YouTube description, if any;
   - the stage timings table;
   - anything you added to `guides/troubleshooting.md`.
   Then finish with the stage 8 message (where the file is, what to watch first, how to ask for
   changes).
