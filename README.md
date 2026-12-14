# Receipt Roller

A dice roller for the **Phomemo M02 Pro** thermal printer. Press **Roll** and it prints a six-sided die
with a random face (1–6), in a random spot and at a random angle on the paper, like it landed there.

The smaller **d20**, **d12**, **d10** and **d4** buttons under it print that die instead, drawn from above
with the rolled number on its top face. The d10 reads 1–10, and a 6 or 9 is underlined like on real dice. Numbered dice tilt at most 35°
either way so the number stays readable.

It's a single `index.html` with no build step and no dependencies. It talks to the printer straight from the browser
over Web Bluetooth.

## Using it

1. Host it somewhere with **https**, because browsers only allow Bluetooth on secure pages. GitHub Pages works:
   repo **Settings → Pages → Deploy from a branch → `main` / (root)**, then open
   `https://dochoffiday.github.io/ReceiptRoller/`.
2. Open the page:
   - **Android:** Chrome.
   - **iPhone / iPad:** the free [Bluefy](https://apps.apple.com/app/id1492822055) browser. Safari (and every
     other iOS browser) can't use Bluetooth. In Safari the page still rolls on screen and says so.
   - **Windows / Mac:** Chrome or Edge.
3. Turn the printer on and close the Phomemo app (the printer only talks to one app at a time).
4. Press **Roll**. The first time, pick **M02 Pro** from the list. After that each press just prints.

Reloading the page forgets the printer (a browser rule), so the next Roll asks again.

### Settings (bottom of the page)

- **Darkness:** Light / Medium / Dark. Dark is the value other M02 Pro projects use, and it's the default.
- **Test print:** prints a calibration strip (see below).
- **Forget printer:** disconnects, so the next Roll asks which printer to use.
- **List every Bluetooth device:** use this if the printer doesn't show up under its usual name.

## First-time check

Press **Test print** once. On a correct print:

- the black frame touches **both** edges of the printable area,
- the ticks along the top are **5 mm apart**.

If it comes out slanted or garbled, the printer wants a different row width: change `PRINT_WIDTH`.

## Things you can change

All at the top of the `<script>` in `index.html`:

| Constant | Default | What it does |
|---|---|---|
| `PRINT_HEIGHT` | 420 | Rows per roll (300 rows ≈ 25 mm of paper) |
| `DIE_SIZE` | 190 | d6 edge in dots (≈ 16 mm). The other dice are sized by their `ring(...)` radii under "Dice shapes". |
| `TILT` | 35° | Most a numbered die tilts either way |
| `FEED_LINES` | 4 | Paper fed after each print so the die clears the tear bar |
| `CHUNK` / `CHUNK_DELAY_MS` | 128 / 20 | Bluetooth write size and pause. Raise the delay if prints come out garbled. |

A roll is about 30 KB, roughly 5–7 seconds over Bluetooth.

## How it talks to the printer

From open-source reverse-engineering work, mainly [s04/phomemo](https://github.com/s04/phomemo) (verified on a
real M02 Pro), with [vivier/phomemo-tools](https://github.com/vivier/phomemo-tools) and
[dcromp/pocket-print](https://github.com/dcromp/pocket-print):

- Bluetooth LE service `FF00`: write to `FF02`, replies on `FF03`.
- Job: `1B 40` reset, `1F 11 02 n` darkness, `1B 61 01` centre, then `1D 76 30 00 wL wH hL hH` raster blocks
  (72 bytes per row = 576 dots at 300 dpi, at most 255 rows per block, 1 = black), then `1B 64 n` to feed.
- A data byte of `0A` is swapped for `14`, because the printer treats a lone `0A` as a line feed.
- The printer answers `1A 0F 0C` when it finishes a print, so the button stays disabled until then. It answers
  `1A 04 nn` to a `1F 11 08` battery query (shown in the header).

## Testing locally

```
python -m http.server 8765
```

Then open `http://localhost:8765`. Chrome allows Bluetooth on localhost.

## Status

Checked in a desktop browser against a fake printer: the encoded bytes decode back to the exact image, every die
type always stays inside the paper, rolls are fair (crypto-random, no modulo bias), and connect, print, sleep and
reconnect all behave. **Not yet tried on a real M02 Pro or in Bluefy.**
