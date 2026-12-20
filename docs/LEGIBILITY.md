# Legibility: text sizes, typefaces and space on MPC / Force screens

A spec for plugin skins: what text size is readable on an MPC or Force screen, which typefaces to use, and how to find
room for big text in a layout. Hand it to an agent with "make this plugin's skin follow docs/LEGIBILITY.md". It works
for any skin builder (layout.conf, an art script of the port's own, HTML art) and for both SDKs: this community
framework and Inmusic's official `mpc-plugin-builder-sdk` (its `ui.json` generator, `tools/gen_ui.py`, or hand-written
`skins/`). Both end in the same `Plugin Skins/TUI.json` that MPC draws.

**Where the numbers come from (2026-11-28, Akai Force).** SurgeXXL's skin was measured and reworked until its owner,
who wears glasses, could read every text at arm's length; the final result was checked on the device. Before:
0.6-1.1 mm letters ("bordering on painful"; "take off my glasses and put my face against the display"). After: 1.3 mm
and up everywhere ("I can see everything"). The SurgeXXL repo (`tools/text_audit.py`, `tools/skin_preview.py`,
`tools/panel_art.py`, `tools/panel.py`) is the reference implementation.

## 1. Measure letters in millimetres, not font sizes

- **Screen density.** The Force's 7" 1280x800 screen is about **215.6 ppi**, and the plugin area (1280x628) is drawn
  1:1 on it. 1 px = 0.118 mm. A layout that looks fine on a desktop monitor (~100 ppi) is half that size on the device.
  (Other 7" 1280x800 MPCs have the same density; this spec was verified on a Force only.)
- **What the eye reads** is the letter height: the **x-height** for mixed case ("Cutoff"), the **cap height** for ALL
  CAPS ("CUTOFF"). Measure it from the font's glyph box (`font.getbbox("x")` / `"H"` at the size used), then
  `mm = px * 25.4 / 215.6`. A font size alone says little: typefaces differ by 20 % at the same size.
- **MPC's own text is sized differently.** A `Label`'s `textStyle.font.height` (MPC draws values, readouts, names
  live) is the font's whole line height in px (ascent + descent, as JUCE counts it), not its size: for Titillium that is
  about **1.52 x** the CSS/PNG font px (COMMUNITY_SKINS.md; Titillium's line is 1.55 x its size). MPC height 22 is a
  ~14.5 px font. Inmusic's `ui-reference.md` calls the height "pixels": the same number.

## 2. Minimum sizes

| Band | Letter height | Verdict on the device |
|---|---|---|
| painful | < 1.2 mm | unreadable without leaning in |
| hard | 1.2-1.6 mm | readable with effort |
| small | 1.6-2.2 mm | comfortable for most text |
| ok | >= 2.2 mm | for what you read most |

Targets per role (what SurgeXXL ships; sizes are for the typefaces in section 3):

| Role | Target | Size |
|---|---|---|
| Live value under a control (`-12.5 dB`) | >= 1.4 mm | MPC height 36-38 (34 where the pitch forces it) |
| Control names, option buttons, popup list entries | >= 1.6 mm | drawn 24-26 px, popup lists 28 px |
| ALL-CAPS small labels (MUTE, ROUTE, DRIVE) | >= 1.8 mm cap | drawn 22 px |
| Section headers, frame titles | ~2.1 mm cap | drawn 24 px |
| The main readout (preset, wavetable, patch name) | >= 2.2 mm | MPC height 56 |
| A popup field's selected option | as big as its longest option allows | MPC height 37-46 |
| Diagnostics read rarely (CPU, timing lines) | >= 1.0 mm | MPC height 28 |

Rules:
- **Generated skins fall short too.** Inmusic's `tools/gen_ui.py` (2026-11) gives names MPC height 24-26, values
  26-30 and segment captions 22, in Titillium Regular: 0.8-1.2 mm. Raise them to the targets above (or hand-write the
  skin) for any plugin meant to be read on the device.
- **No role is exempt.** Every text has a target; a size set once as a constant for a whole class of widgets and
  never checked is how SurgeXXL's popup fields stayed at MPC height 22 after everything else had grown.
- **Same role, same size** on a page and across pages. Pick the size for the tightest place of that role.
- A label box must be at least **0.8 x its MPC height** tall, or MPC clips it.

## 3. Typefaces

- **Text drawn into pictures** (names, buttons, headers, option lettering, anything baked into PNGs):
  **Barlow Condensed SemiBold** (SIL OFL 1.1; Google Fonts `ofl/barlowcondensed`; ship the `.ttf` with its `OFL.txt`).
  At the same x-height it is about **23 % narrower** than Titillium Web; measured over 834 strings it gives 27 % more
  letter height for the same width (Barlow Semi Condensed and Roboto Condensed: +13 %, IBM Plex Sans Condensed: +5 %).
  Arial Narrow cannot be shipped (its licence forbids redistribution).
- **Normal letter spacing.** Tightening by 4 % gained another 10 % but crowded the letters ("Cutoff", "Keytrack").
- **Text MPC draws live** (values, readouts): MPC has **Titillium Web** and **Roboto** built in (NOTES.md "Skin
  fonts"), and Inmusic's SDK documents a third, **Nexa** (`ui-reference.md` 1.5; not measured here: a geometric face,
  unlikely to be narrower). Any other name falls back to Titillium, and no font can be shipped for live text. Use
  Titillium Web SemiBold. The skin format has no tracking or horizontal-scale setting, so live text can only get
  narrower by getting shorter (section 4).
- The mix (Barlow drawn, Titillium live) reads as one design in the same colours and weight.

## 4. Make text shorter before making it smaller

Engine-side (the plugin produces the value text, so it decides its length):
- **Compact value text:** no trailing zeros after a decimal point (`12.50` -> `12.5`, `0.00` -> `0`); at most **4
  significant digits** (`297.94 Hz` -> `297.9 Hz`); **kHz from 1000 Hz** (`3838.59 Hz` -> `3.84 kHz`); short units
  (`semitones` -> `st`, `cents` -> `ct`); `(Left)` / `(Right)` / `(Center)` -> `L` / `R` / `C`. SurgeXXL's longest
  value went from 16 to 9 characters. It shortens MPC's automation lists and Q-Link overlay too.
- **Long option names**: shorten the display name of the few that are far longer than the rest ("Polyphonic Aftertouch"
  -> "Poly Aftertouch"). Never change the number or order of options (saved projects store them by index).

Skin-side (drawn text):
- **Two lines** for a name too wide for one: break between words.
- **Abbreviate** a word only when two lines are not enough (`Horizontal` -> `H`, `Frequency` -> `Freq`).
- **Squeeze** a word still too wide horizontally, to **no less than 85 %** of its width (below that the letters look
  distorted). Cut it only as the last resort.

## 5. Use the space

Before shrinking any text, look for room. In SurgeXXL every page had some: empty columns, wide margins, a sparse
column beside a crowded one. In order of preference:

1. **Use empty space.** Move or resize text into areas nothing uses.
2. **Rebalance columns.** Give a crowded group pitch from a sparse one: SurgeXXL's OSC sliders went from 90 to 100 px
   apart because the Pitch/Octave column next to them was mostly empty.
3. **Restack groups.** Two groups side by side that leave too little width per control often fit one above the other
   (SurgeXXL's Amp and Filter envelopes: eight sliders 72 px apart became two rows of four 96 px apart).
4. **Shrink graphics before text**: shorter slider travel, smaller knobs, narrower slots. Keep controls big enough to
   touch, and remember that many users turn Q-Links and use the screen to look; a short slider is fine for them.
5. **Move a value beside its control** (left-aligned to its right) when the space below is taken.
6. **Shorten** (section 4), then **squeeze** to 85 %.
7. Only then reduce a size, and never below its role's minimum. If it still does not fit, the layout needs a bigger
   change: say so rather than ship text below the minimum.

Constraints to respect while moving things:
- Plugin area 1280 x 628 px. Popup lists open below their field (else above), adding columns until they fit, with
  column pitch about the field's width + 88 px: a wider field can push its list past the page edge (SurgeXXL's 40-item
  MOD source list fits only while its field is at most 246 px wide). Check every popup's list after a change.
- The Q-Link sidebar covers x >= ~1025 while a Q-Link is touched (NOTES.md): don't put controls there that you watch
  while turning.
- Filmstrips: at most 12288 px tall; MPC cuts a strip into frames of image height / `numFrames` (Inmusic's
  `ui-reference.md`: 127 frames, `numFrames` 127), so `numFrames` = the frame count. SurgeXXL's Pitch knob crept with
  94 frames tagged 93. (This framework's knob strips are 128 frames tagged 127, as NOTES.md has them; seen working.)

## 6. Procedure for an agent

1. **Inventory every text** on every page: the drawn ones (log each string with its font, px, anchor and the box it
   must fit while the art script draws it; SurgeXXL's `log_text` in `tools/panel_art.py` writes
   `build/skin_texts.json`) and the live ones (every `Label` in `TUI.json`, with its font height and box).
2. **Measure** each one's letter height in mm with the real font and the real string: for live values, the widest
   value text the engine actually produces (SurgeXXL: `engine_test <stage> --values`), not a guess. List what is below
   its role's minimum and how far each text could grow before it meets a control, another text, a frame line, the page
   edge or its own box (`tools/text_audit.py`).
3. **Choose sizes per role** from the targets, then **rework the layout page by page** (section 5).
4. **Verify offline:** re-run the audit (nothing below its minimum, nothing overlapping) and render each page as MPC
   would draw it, with real value texts and each popup field showing its longest option (`tools/skin_preview.py`).
   Look at every page picture: an audit only sees the boxes it knows.
5. **Verify on the device**, one page first as a pilot: the sizes chosen there become the template for the rest.
   A skin change needs an MPC restart (NOTES.md).

## 7. Checklist

- [ ] Every text, drawn and live, measured in mm; none below its role's minimum (section 2).
- [ ] Drawn text in Barlow Condensed SemiBold, live text in Titillium Web; the font licence shipped.
- [ ] Value text compact (section 4); long option names shortened for display only.
- [ ] No overlaps; every popup list inside the page; label boxes >= 0.8 x their MPC height.
- [ ] Same role, same size across pages.
- [ ] Every page previewed with real values; one page tried on the device before the rest.
