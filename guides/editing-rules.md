# The editing rules

These rules come from editing real long-form YouTube videos with Claude Code, round after round, and
turning every correction into a rule. They are written for any talking-head video. Every stage follows
them. When a rule can't be met, pick the closest option, do it, and say so in the stage report.

Time units: `s` = seconds, `ms` = milliseconds (1/1000 s), `f` = one frame (1/30 s at 30 fps ≈ 33 ms).

---

## 1. The voice comes first

- **Check the audio before anything else.** A bad recording found after the edit costs a day; found
  first it costs a minute.
- Good audio: the gap between speech and background noise (the "signal-to-noise ratio", SNR) is about
  40 dB or more. Under ~30 dB is a problem (hiss, room echo, a camera's built-in mic).
- If the voice is bad, stop and tell the person. Their options, best first:
  1. re-record (best);
  2. repair with AI speech enhancement at **40–65% strength, never 100%** (100% sounds robotic and
     "AI"). Always give a labelled A/B (original, option A, option B), never one maxed-out result.
- Never raise loudness piece by piece during the edit. All loudness work happens once, in the master
  (stage 7).

## 2. The rough cut: deep, clean cuts

The goal: the person sounds sharp and fluent, with no dead air, and nobody can hear a cut.

- **Audio decides where to cut; the picture only raises flags.** Mouths can look still while a soft
  sound is starting, so never auto-cut on mouth movement.
- **Cut in on the first voiced sound of the first word, 1 frame early.** A soft "s", "f" or "h" at the
  start of a word belongs to the word: keep it. Breaths, lip smacks, clicks and "mm" before the word go.
- **Cut out after the last word's own release, plus 2 frames.** The release is the vowel dying away, a
  trailing "s/z", or a breathy end. Room echo and the breath after it go.
- **Watch word endings.** Automatic cutting often clips quiet endings: "-s", "-t", "-th", "-ng"
  ("works", "minutes", "thing"). After cutting, check every cut-out: if a sound is attached within
  ~80 ms after it, extend the cut to include it. Do this check once; running it twice moves cuts too far.
- **Pauses of ~260 ms or longer go.** Shorter pauses inside a sentence stay: that's natural rhythm.
  - A pause that spans a cut (the end of one kept piece + the start of the next) counts as one pause.
  - Exception: **before a line the person reads aloud** (a quote, a comment, a prompt) keep ~0.7 s,
    but only if the viewer sees them reading. If a graphic shows the text instead, cut the pause.
- **Retakes: keep the last complete take** of a line. Remove false starts, restarts, and the abandoned
  earlier versions. The transcript can time a retake's first word ~0.2 s late, so check that no 1–2
  word fragment of a dropped take survives.
- **Stumbles and fillers:** remove "um", "uh", stutters and doubled words when there is a clean place to
  cut. If there isn't, leave it and note it in the cut log. Keep fillers that are part of how the person
  talks when removing them would make a sentence sound chopped.
- **No dead frames at either end of a piece.** Zero still, silent frames before the first word of a
  kept piece.
- **Mouth clicks inside the pauses you keep:** find short clicks/smacks in kept pauses and mute them
  (silence that small stretch of audio, keep the picture).
- **The last line keeps ~0.8 s of the real take after its last word,** fading to silence. It is the end
  of the video, not a join; a tight cut there feels like the video was chopped off.
- **Demo moments** (the person stops talking to let something play, e.g. a sound or a clip): at least
  2 s per sample. Never squeeze them.
- **Fix the transcript** where it matters later: names, brand names, numbers. If a number can't be
  verified, flag it instead of guessing.

A typical first-time talking-head recording loses 25–45% of its length in the rough cut.

## 3. The edit plan: every visual has a job

- **Plan from the transcript of the CUT video,** never from the script or the raw recording, and with
  word times measured on the cut.
- **The one test:** every graphic must either make a point land harder (it carries value: a number, a
  list, a comparison, a step, a name) or keep the viewer watching (it adds pace at a moment that would
  sag). If it does neither, it's decoration: cut it.
- **The hook:** stay on the person's face until the first word that carries the hook's visual, then
  show it. The first 30 seconds are the densest part of the video.
- **Setup, promise and reassurance lines stay on the face** ("here's the part nobody tells you",
  "stick with me"). They are the breathers between graphics, and they get captions + a push-in.
- **Reveal on the word.** An element that belongs to a word appears on that word or up to ~0.25 s
  before it, **never after**. A list item appears as it is spoken; items not spoken yet are hidden.
  A number appears when it is said, and every in-between value of a counting number is right.
- **One or two things on screen at once.** Two lines of text maximum per card.
- **A list is one persistent graphic** whose items appear one by one, not a new graphic per item.
- **Don't repeat the same graphic type back to back** (lists excepted). A graphic move shows once,
  twice at most per video.
- **Show the real thing for real things.** If the person mentions a real website, app, document or
  result and has a screenshot or recording of it, show the real one. Never a made-up mock-up presented
  as real. If they don't have it, use a clean typographic card instead, or ask for the asset (once, in
  one message).
- **Chapters:** split the video into an intro (hook), 2–6 chapters and an ending (CTA). Each chapter
  opens with a clear visual moment (a title card or the chapter's first graphic).

## 4. Placing graphics

- **Hard cuts in and out** of full-screen graphics. No crossfades or dissolves between the face and a
  full-screen graphic unless the style explicitly asks for them.
- **No two graphics overlap.** When one full-screen graphic ends and the next starts, they share the
  exact cut frame: no face frame may flash between them.
- **No face gap under 0.4 s between two graphics.** Extend the first graphic (hold its last frame)
  instead of flashing the face for a few frames.
- **Never cut mid-word.** Graphic in/out points sit on word boundaries.
- **Snap everything to the frame grid** (multiples of 1/30 s), so picture and sound stay in sync.

## 5. Captions and face push-ins

- **Captions are the person's real words,** spelled right (names, brands, numbers fixed). Never
  paraphrase.
- Short chunks (one idea, about 2–6 words), timed to the words, from the active style.
- **Push-ins** (a slow, smooth zoom toward the face) add energy to face time:
  - centred on the **measured** face position (use a face detector, never a guess);
  - **never more than 1.15× on a 1080p camera, 1.12× on a 720p camera** (it's already being enlarged
    to 1080p, so more looks soft);
  - vary the amount (the style's `pushin.levels`) and **never the same amount twice in a row**;
  - a face line between graphics starts at 1.00 and pushes in over the line; a long face stretch gets
    a framing change at least every 6–8 s (a push-in, or a hold at a new size after a cut);
  - punchlines, numbers said on camera, direct questions to the viewer and the first line of a new
    chapter are the best places for the strongest push-in;
  - **hide jump cuts:** where the rough cut joins two takes on the face, change the size at the cut
    (e.g. 1.08 → 1.00, or 1.00 → 1.10). The same size on both sides makes the jump obvious;
  - check every push-in's last frame: the head is never cropped (hair near the top is the usual limit).
- Leave very short lines (under ~1 s) without a push-in.

## 6. Music

- **Music follows the emotion of each section.** The hook builds excitement. **The first chapter
  keeps the hook's energy** (dropping to a calm track right after the hook kills it). Later sections
  can settle, but **calmer never means boring**: setup and explanation stretches keep drive.
- **Pick tracks by their measured energy curve** (loudness over time), not by their title. Start a track
  where its energy kicks in, on a beat, not at 0:00 if its intro is quiet.
- **The music never gaps.** If a track runs out before its section ends, loop it back on the beat
  (a crossfade aligned to whole bars), never a sudden restart.
- **Level:** music sits about **14–16 dB under the voice** while they speak (the voice clearly on top).
  It may rise a little in pauses and wordless moments. Level-ride each track so it doesn't jump, then
  set every section to the same gap under the voice. A dense, bright track needs ~1.5 dB more room.
- **Chapter transitions:** a riser (a build-up sound) peaks exactly on the chapter's first frame, a
  soft hit lands there (about as loud as the voice, never driving the final limiter), and the next
  section's music starts hard on that frame. Short videos (under ~90 s) get one track and at most one
  transition.
- **The music is fully out before the last line.** The last line is voice only.
- No music inside graphics: music is one continuous bed under the whole video.

## 7. Sound effects

- Sound effects support what's on screen; they never compete with the voice. In speech they sit
  roughly 10–17 dB under the voice. The only exception is the chapter hit (about as loud as the voice,
  for a moment).
- How many depends on the style (`theme.json` → `sound.sfxDensity`). Fewer, well-placed sounds always
  beat a noisy mix.
- Sound lands on the frame the thing happens (a hit on the first frame of a cut, a pop on the frame a
  number appears), never a frame or two after.
- Push-ins get no sound.

## 8. Loudness and export

- Final loudness **−14 LUFS integrated** (YouTube's playback level), **true peak ≤ −1 dBTP** (no
  hidden clipping after YouTube re-encodes). Measure it on the final MP4 file, not on an intermediate
  WAV: ±0.2 LU of −14 passes.
- Get there with gentle voice compression + gain + a true-peak limiter. A limiter lowers loudness a
  little, so measure again and correct until it lands.
- 1920×1080, 30 fps, H.264 (good quality: CRF 18 or better), AAC 320 kbps.

## 9. Quality checks (measure, then look)

- Every cut: no clipped first or last syllable, no leftover retake fragment, no breath, no dead frame.
- Every graphic: its first frame and the frame before it; text matches the words under it; numbers
  are right including in-between values; nothing meant to appear on a word is already visible in its
  first frame; no face frame flashes between back-to-back graphics.
- Every push-in: no head crop, centred on the face.
- Audio: voice on top everywhere, music never gaps, no clicks at cuts, last line voice only,
  −14 LUFS / ≤ −1 dBTP on the final file, picture and sound the same length.
- Look at frames as contact sheets (a grid of thumbnails in one image), not one by one.

## 10. Fix rounds

- Anything the person removed on purpose stays removed.
- A note that is really a rule for the whole video ("never blur my links", "captions bigger") is
  applied everywhere, not only where they noticed it.
- One fix at a time, each re-checked, versioned (`_v2`), with a table at the end: their note → what
  you did → done exactly as asked? → if not, what instead and why.
- Audio-only fixes (music, levels, sound effects) don't need a new picture render: rebuild the sound,
  re-master, re-combine with the existing picture.
