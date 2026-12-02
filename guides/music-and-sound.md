# Music and sound effects: where they come from

Background music and sound effects must be licensed for YouTube. The workflow supports three sources,
used in this order. Claude picks the first one available and says which it used.

## 1. Epidemic Sound (if you have a subscription)

Best quality, no credit line needed, safe for monetised YouTube when your channel is linked to your
Epidemic account.

- **With the Epidemic Sound connector in Claude** (claude.ai → Settings → Connectors, if available on
  your plan): Claude searches by mood and energy, downloads the tracks and sound effects into
  `library/music/` and `library/sfx/` itself.
- **Without the connector:** download 4–8 tracks yourself from epidemicsound.com (pick the mood the
  style asks for: `theme.json` → `sound.musicMood`), and drop the files into `library/music/`. Add a few
  sound effects (a riser, a soft hit, a whoosh, a soft click) into `library/sfx/` if you like; otherwise
  Claude makes them (option 3 below).
- Remember to link your YouTube channel in your Epidemic account so you don't get copyright claims.

## 2. Free: YouTube Audio Library (no subscription, a few minutes by hand)

YouTube Studio → Audio Library. Filter **"Attribution not required"**, pick 4–8 tracks that match the
style's mood, download them into `library/music/`. Free for YouTube videos, no credit needed.

## 3. Free and fully automatic: Kevin MacLeod's library (incompetech.com)

No account, no subscription, nothing to do by hand. Claude downloads the tracks itself.

- Licence: **Creative Commons Attribution 4.0**: free to use, including monetised YouTube, **as long
  as you put a credit line in the video's description.** Claude writes the exact text to
  `06-final/credits.txt`:
  ```
  Music: "<Track title>" Kevin MacLeod (incompetech.com)
  Licensed under Creative Commons: By Attribution 4.0 License
  http://creativecommons.org/licenses/by/4.0/
  ```
- For Claude: the catalogue is a JSON list at `https://incompetech.com/music/royalty-free/pieces.json`
  (fields: `title`, `filename`, `length` as "HH:MM:SS", `bpm`, `feel`, `genre` (a number code),
  `instruments`, `description`).
  A track downloads from
  `https://incompetech.com/music/royalty-free/mp3-royaltyfree/<filename, URL-encoded>`.
  Filter by `feel`/`description`/`bpm` for the style's mood, prefer tracks 2:30 or longer, download
  6–10 candidates into `library/music/incompetech/`, then pick by measured energy (stage 6). Save the
  catalogue entry next to each file so the credit is exact. Be polite: download only what you need,
  one file at a time.

## Sound effects with no subscription: Claude makes them

Simple sound effects can be synthesised with code, so there's nothing to license:
- **riser:** 2–4 s of filtered noise whose filter opens upward plus a rising tone, getting louder
  toward the end, peaking at a known time;
- **soft hit:** a short low thump (a sine around 50–60 Hz dropping in pitch over ~0.3 s) plus a quick
  noise burst, fast attack, ~0.6 s decay;
- **whoosh:** band-passed noise sweeping in frequency, swelling and fading over 0.4–0.8 s, with its
  loudest point in the middle;
- **tick / soft click:** a 10–25 ms filtered click.
Claude writes `tools/make_sfx.py`, renders them to `library/sfx/generated/` (48 kHz WAV), and records
each file's peak time (risers) or attack time (hits) in `library/sfx/generated/sfx.json` so they land
exactly on the frame.

## Your own files

Anything you drop into `library/music/` or `library/sfx/` is used first, if it fits the style. Only add
files you have the rights to use.
