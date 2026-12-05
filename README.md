# Letter Call Timer

A one-screen HIIT reaction timer for Android. It calls random letters (A–Z), digits (0–9) or colours in a British voice, with a 3‑2‑1 countdown, a beep between letters, a STOP cue and rest between cycles.

**Open it:** https://shadome.github.io/letter-call/

## Install on Android
1. Open the address above in Chrome.
2. Tap **Install** at the top of the timer, or Chrome menu ⋮ → **Install app**.
3. Start it from the home screen, where it is called **Shad Timer** (Shad Letter Call Timer in full). It opens without the browser bar and works offline.

## What it does
- Calls are letters, digits **or** colours (Letters / Digits / Colours tabs), one kind at a time; each kind remembers its own picks. Colours: red, orange, yellow, green, blue, purple, pink, brown, black, white; a colour call fills the display with that colour.
- Any picked call can have its own Before and After, replacing the defaults: **Own times** opens a window listing every picked call. Calls with their own times show a dot.
- Start counts down 5‑4‑3‑2‑1 before the first call; that countdown is not counted in the session time.
- Before / After times around each letter, in steps of 0.05 s, always shown with two decimals (1.00). The random range option is switched off for now; its logic is kept in the code.
- Beep between letters (✓ / ✗ toggle, on by default): sounds when the Before gap starts.
- Pre-beep (0.5 s by default, can be Off or 0.1–3.0 s): a short, higher tick that sounds that long before each call, so you can get ready. It is a different sound from the beep between calls, so the two can be told apart by ear. It sits inside the Before gap and never changes the Before/After timing. The first call of a cycle has the countdown instead. With the beep between calls on, a pre-beep within 0.3 s of it is skipped; with it off, a pre-beep longer than the gap plays at the start of the gap.
- Calls per cycle, number of cycles (or endless), rest between cycles, and which items are in the draw.
- Two British voices, female ♀ and male ♂ (tap one to hear it).
- Repeats (✓ / ✗ toggle, ✓ by default): ✓ lets the same letter come twice in a row, ✗ never does.
- Defaults: letters A–D, repeats allowed, before 1.00 s, after 1.00 s, 12 letters per cycle, 8 cycles, 15 s rest, beep between letters on, pre-beep 0.5 s.
- Start, pause, reset. Keeps the screen on while a session runs and pauses itself if the app goes to the background.
- Settings are remembered on the phone.

## Project layout
| Path | What it is |
|---|---|
| `index.html`, `sw.js`, `manifest.webmanifest`, `icons/`, `fonts/` | The published app (generated, served by GitHub Pages) |
| `src/template.html` | The app source: layout, styles, timer engine, sounds |
| `src/voices.js` | The spoken letters, digits, colours and cues, as embedded MP3 clips |
| `src/sw.template.js` | Offline service worker template |
| `src/build.py` | Builds `index.html` and `sw.js` from the sources |
| `src/tools/` | Scripts that regenerate the voice clips and the icons |

The manifest's `id` is `/letter-call/`, this app's own address: it names the installed app, so it must stay the same, and another app on shadome.github.io must use its own (`/<repository>/`), never `./` or `/`, which would claim the whole site.

## Making a change
Edit `src/template.html`, then run:

```sh
python3 src/build.py
```

Commit and push. GitHub Pages republishes within a minute or two. Installed copies update the next time they are opened with a connection.

## Credits
- Voices generated with [Kokoro](https://github.com/hexgrad/kokoro) (Apache 2.0) via [kokoro-onnx](https://github.com/thewh1teagle/kokoro-onnx).
- Fonts: Big Shoulders Display and Barlow Semi Condensed, SIL Open Font License.
- Beeps and other sound effects are synthesised live in the browser.
