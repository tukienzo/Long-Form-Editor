# Styles

A style is the look of your edit: colours, fonts, captions, the kinds of graphics, how things move,
how much sound design there is. The workflow never invents a look: it builds exactly what the active
style describes.

- `active-style.txt` holds one line: the folder name of the style in use (for example `starter`).
  To switch styles, change that line, or just tell Claude "use my <name> style for this video".
- `starter/` is the neutral style that comes with the pack, so your first edit works right away.
- `BUILD-MY-STYLE.md` (in `prompts/`) makes a new folder here from a reference you give it.

## What a style folder contains

| File | What it is |
|---|---|
| `STYLE.md` | the style guide in words: the feel, the rules, and a description of every graphic type, precise enough to build |
| `theme.json` | the same decisions as numbers: colours, fonts, sizes, timings (format below) |
| `reference-study.md` | only for styles built from a reference: what was measured and how each decision was made |
| `samples/` | still frames rendered in this style (the style test sheet) |

## `theme.json` format

Every style's `theme.json` has these keys. Values are examples.

```json
{
  "name": "My Style",
  "canvas": {"width": 1920, "height": 1080, "fps": 30},
  "colors": {
    "background": "#14171C", "surface": "#1E232B", "text": "#F4F6F8", "muted": "#9AA3AF",
    "accent": "#4C8DFF", "accentText": "#FFFFFF", "negative": "#FF5A5F", "line": "rgba(255,255,255,0.10)"
  },
  "fonts": {
    "heading": {"family": "Inter", "weight": 800, "source": "google", "letterSpacing": -0.02},
    "body":    {"family": "Inter", "weight": 500, "source": "google"},
    "numbers": {"family": "Inter", "weight": 800, "source": "google", "tabular": true},
    "captions":{"family": "Inter", "weight": 700, "source": "google"}
  },
  "type": {"title": 112, "statement": 84, "stat": 260, "body": 46, "label": 28},
  "layout": {"marginX": 140, "marginY": 110, "align": "left", "radius": 14},
  "captions": {
    "enabled": true, "coverage": "all-face", "layout": "line",
    "position": "bottom", "y": 0.86, "size": 54, "maxWordsPerChunk": 5,
    "maxCharsPerLine": 30, "lines": 1, "case": "sentence", "color": "#FFFFFF",
    "highlight": {"what": "numbers-and-names", "color": "#4C8DFF"},
    "box": null, "shadow": "0 2px 14px rgba(0,0,0,0.65)",
    "fallback": {"shadow": "0 0 2px rgba(0,0,0,0.9), 0 2px 6px rgba(0,0,0,0.85)", "box": "rgba(20,23,28,0.72)",
                 "boxRadius": 10, "boxPadding": [10, 22], "use": "when the background behind captions is light or busy"},
    "enter": {"frames": 4, "rise": 8}, "exit": "cut"
  },
  "pushin": {"enabled": true, "levels": [1.05, 1.08, 1.11], "max1080": 1.15, "max720": 1.12,
             "ease": "inOutSine", "everyFaceLineLongerThan": 1.2},
  "motion": {"enterFrames": 10, "ease": "outCubic", "rise": 24, "stagger": 4, "exit": "cut",
             "counterFrames": 20, "cameraMoves": false},
  "graphics": {
    "types": ["title", "statement", "stat", "list", "steps", "compare", "quote", "image", "split", "lowerthird"],
    "shareOfRuntime": [0.25, 0.4], "maxGapSeconds": 30
  },
  "sound": {"sfxDensity": "low", "musicMood": "modern, steady, light electronic", "musicGapDb": 15},
  "background": {"kind": "flat", "vignette": 0.25}
}
```

`captions.coverage`: `all-face` | `hook-then-keywords` | `keywords` | `none`. For multi-tier caption
layouts, give each tier its own size and `maxCharsPerLine` (a 140 px line holds far fewer characters
than a 64 px one). `captions.layout`: `line`, `word-by-word`
or the name of a layout `STYLE.md` describes in detail (e.g. `two-tier`). Styles may add their own keys
(e.g. a drift on graphics); `STYLE.md` must explain every key that isn't listed here.

Rules for every style:
- Fonts must be **free for commercial use** (Google Fonts are; check the license of anything else).
  If a reference uses a paid font, pick the closest free one and say so in `reference-study.md`.
- No logos, names, characters or artwork belonging to someone else. A style is "inspired by" a
  reference's design decisions, never a copy of their brand.
- `graphics.types` only lists types that `STYLE.md` describes in detail.
