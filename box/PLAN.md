# Receipt Roller Box: build plan

A small box with the same buttons as the web page: one big **Roll** button (d6) and four smaller ones
(**d20, d12, d10, d4**). Press one and the M02 Pro prints that die. No phone, no app.

```
 [ Roll ]  [d20] [d12] [d10] [d4]
     \        |     |     |    /
      XIAO ESP32-S3 (in the box) ──Bluetooth LE──▶ Phomemo M02 Pro
```

The box sends the **same printer commands** as `index.html`, and its dice are drawn by **the same drawing code**,
exported as images, so a box print and a web print look identical.

Planned 2026-12-10. Nothing is bought, built or tested yet.

---

## Parts

Prices are approximate (December 2026). Check the listing when ordering.

| Part | Why this one | ≈ Price |
|---|---|---|
| [Seeed XIAO ESP32-S3](https://wiki.seeedstudio.com/xiao_esp32s3_getting_started) | Tiny, USB-C, Bluetooth LE, **built-in LiPo charger**, ~14 µA asleep, 8 MB flash for the dice images | $7.50 |
| 1 × [60 mm arcade button with LED, red](https://www.adafruit.com/products/1190) | The big Roll button, like the page | $6–10 |
| 4 × [30 mm arcade button](https://www.adafruit.com/products/3489) | d20, d12, d10, d4 | $2.50–4 each |
| 3.7 V LiPo, 1000–1200 mAh, with leads | Battery inside the box (optional, see decisions) | $10 |
| Small slide switch | Cuts the battery for storage | $1 |
| 5 mm LED + 220 Ω resistor | Status light (ready / printing / no printer) | $1 |
| Passive piezo buzzer (optional) | A dice-rattle sound on each roll | $1 |
| Hook-up wire, quick-connect (spade) terminals to fit the button tabs, heat-shrink | Wiring | $5 |
| PLA, printed on the P1S | Enclosure | — |

**About $35–45** all in. Tools: soldering iron, wire strippers, USB-C cable.

The arcade buttons' own LEDs aren't wired in this plan: they're built for 5–12 V, and the board runs at 3.3 V.

The XIAO's Bluetooth uses a small external antenna on a U.FL plug. Clip it on before testing, and leave room
for it inside the box.

---

## Wiring

Every button goes between a pin and **GND**; the board's internal pull-ups do the rest (no resistors).
All button pins are RTC pins (GPIO 1–21), so **any button can wake the box from sleep**.

| Connection | XIAO pin | GPIO |
|---|---|---|
| Roll (60 mm) | D0 | 1 |
| d20 | D1 | 2 |
| d12 | D3 | 4 |
| d10 | D4 | 5 |
| d4 | D5 | 6 |
| Status LED (+ 220 Ω to GND) | D8 | 7 |
| Piezo (other leg to GND) | D9 | 8 |
| Battery + (through the slide switch) / − | BAT+ / BAT− pads on the back | — |

D2 (GPIO 3) is skipped because it's a boot-strapping pin on the ESP32-S3 (it selects the JTAG source). This pin map
was checked against [Seeed's pin table](https://wiki.seeedstudio.com/xiao_esp32s3_getting_started).

---

## What the firmware does

Written in C++ with the Arduino framework (PlatformIO), using the NimBLE-Arduino Bluetooth library.

1. **On power-up or wake** it looks for a printer named `M02 Pro`, connects and remembers its address, so later
   connections are quicker.
2. **Press a button** and it picks the number with the chip's hardware random number generator (no modulo bias,
   same as the page). It then places that die's image at a random spot and tilt on a 576 × 420-dot strip:
   0–90° for the d6, ±35° for the others.
3. **It prints** with the same bytes as the page: `1B 40`, `1F 11 02 04`, `1B 61 01`, `GS v 0` blocks of 72 bytes
   per row, the `0A`→`14` swap, then `1B 64 04`. Writes are paced like the page. It waits for the printer's
   `1A 0F 0C` "done" reply and ignores presses until then.
4. **Status LED:** slow blink means looking for the printer, steady means ready, fast blink means printing, and
   three quick flashes mean it can't find the printer.
5. **Sleep:** after 10 idle minutes it disconnects and goes to deep sleep. **The press that wakes it also rolls**
   (the firmware reads which button woke it).
6. **Hold Roll for 3 seconds** for the test strip.

### Dice images

The box can't run the page's canvas code, so a small export tool renders every face from that same code into
1-bit images: 6 + 20 + 12 + 10 + 4 = 52 faces, about 400 KB, which fits easily in flash. The board rotates and
places them itself. To make this work, the drawing code moves out of `index.html` into a shared `dice.js`
that both the page and the export tool load.

### Repo layout (planned)

Only `index.html`, `README.md` and this file exist so far. The rest is where things will go once the firmware
and export tool are written.

```
index.html, dice.js           web page (drawing code shared with the box)
tools/export-dice.html        writes box/firmware/src/dice_art.h from dice.js
box/PLAN.md                   this file
box/firmware/platformio.ini
box/firmware/src/main.cpp     buttons, LED, buzzer, sleep
box/firmware/src/printer.*    Bluetooth + M02 Pro commands
box/firmware/src/dice.*       roll, placement, rotation
box/firmware/src/dice_art.h   generated
```

---

## Enclosure

- A sloped-top box, about 170 × 120 mm, 30 mm tall at the front rising to 55 mm at the back. The layout mirrors
  the page: the 60 mm Roll button centred and the four 30 mm buttons in a row in front of it, 37 mm apart.
  **d20 d12 d10 d4** labels are raised in a second colour (AMS). 120 mm deep is the least that fits the labels;
  the mockup (2026-12-10) showed 110 mm was too tight.
- A die face on the Roll button: five white pips as a sticker on the red cap, so it reads as the d6.
- Cut-outs for USB-C (charging and programming), the slide switch and the LED. A screwed-on bottom plate.
- **Optional printer dock:** a tray at the back that holds the M02 Pro (about 86 × 82 × 42 mm and 197 g; measure
  yours), so paper comes out over the top and it's all one object. With the dock the whole thing is about
  170 × 215 mm. The printer sits about 12 mm deep in its tray, with its top roughly 85 mm off the table.
- It would be built like the other projects: a C# generator in `3D Prints\Receipt Roller Box\`, added to the P1S
  project builder.
- **Fit test first:** a small coupon with a few hole sizes and lid thicknesses for each button. Arcade buttons are
  fussy about both.

---

## Build order

1. **Proof of concept (one evening).** Only the board and one button on a breadboard: connect to the M02 Pro and
   print a d6. This is the one real unknown, so it comes first.
2. **All five dice:** the export tool and art, rotation, LED, sleep and wake.
3. **Fit-test coupon** printed on the P1S. Adjust hole sizes.
4. **Enclosure + battery.**
5. **Assemble**, run the test strip, and roll a lot.

---

## Decisions for you

- **Battery inside, or USB-powered?** A battery makes it a real grab-and-go toy. The board charges slowly
  (50 mA, so roughly a day from empty for 1200 mAh), but asleep it lasts a very long time. USB-only is
  simpler: plug it into a wall adapter or power bank.
- **Printer dock, or a separate box?**
- **Rattle sound:** yes or no?

## Risks and unknowns

- **ESP32 → M02 Pro over Bluetooth LE is untested here.** The commands are verified on a real M02 Pro
  ([s04/phomemo](https://github.com/s04/phomemo), from a Mac). An original ESP32 is known to print to an
  M02 Pro over Bluetooth *Classic* ([mini-journal-thermique](https://github.com/croufts/mini-journal-thermique)).
  Step 1 settles it. If LE misbehaves, the fallback is that project's route: an original ESP32 board with
  Classic, which costs about the same but has no battery charger.
- **The printer switches itself off when idle,** and the box can't turn it back on. Check whether the Phomemo app
  lets you lengthen this. Phomemo documents an auto-shutdown setting under *Manage Devices* for the M02; it's
  unconfirmed for the Pro.
- **One connection at a time:** while the box is connected, the phone app and the web page can't use the printer.
