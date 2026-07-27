# for-dorra

A single-page "home video" birthday site. Everything is in `index.html` — no build step,
no dependencies. Edit the `CONFIG` object near the top of the `<script>` block to change
every word on the page.

## Run it locally

```bash
python -m http.server 5180
```

Then open http://localhost:5180

> Opening `index.html` directly with `file://` mostly works, but audio and the photo
> auto-detection behave better over a real server. Use the command above.

## Files to drop in

Everything below is **optional**. Anything missing is detected and the matching section
just stays hidden — the page never shows a broken image or a dead play button.

| Path | What it is | Status |
|---|---|---|
| `photos/1.jpg` … `photos/10.jpg` | The reel. Missing numbers are skipped, so you can add them one at a time. | in |
| `bloopers/1.jpg` … `bloopers/8.jpg` | The outtakes grid after the credits. Whole section is hidden until at least one exists. | in |
| `first-time.mp3` | "The first time I said it" recording. Section stays hidden without it. | in — 0:43 |
| `music.mp3` | Background track ("my taste"). If absent, a soft Web Audio chord loop plays instead. | missing |
| `metal.mp3` | Second track ("her taste"), reached with the bottom-right toggle. | missing |
| `voice.mp3` | You reading the letter. Section stays hidden without it. | missing |

Photos were re-encoded to JPEG, rotated upright from their EXIF, capped at 1600px
(900px for outtakes), and stripped of metadata — so no GPS coordinates ship with the
page. Originals are untouched in the WeTransfer zip.

Captions for each photo live in `CONFIG.photos`. Reorder or rename freely — just keep
`src` pointing at a real file.

## Still to write

These are placeholders in `CONFIG` and read as placeholders on the page:

- `timeline` — the four entries are instructions to yourself, not real memories. Replace them.
- `stats` — the numbers are jokes; adjust to taste.
- Photo captions — most are mine, guessed from what's in the frame. Nos. 6, 7, 9 and 10
  especially: swap in the real story.

## Sending it to her

The page is fully static, so any static host works: Netlify Drop, GitHub Pages, Vercel,
or a folder on any web server. Drag the whole `for-dorra` folder in — photos and audio
included — and share the link.

One thing to check before sending: browsers block autoplay, which is exactly why the
site opens on a PLAY button. That first click is what unlocks the sound, so it works on
her phone the same as on a laptop.
