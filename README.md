# Loopy Lamp: removable nameplate held in the hands

A modified lamp body for the "Loopy Lamp - In Love" by 4ma Lab. The heart-shaped groove is replaced by a rectangular nameplate that the lamp holds in front of its belly, so one printed lamp can take many different names.

**Newest designs: Version C and Version D.** The plate drops in from the top through a slit in each hand. The hands stay fully in front of the plate and hold its side edges, as in the client's reference photo. Start with **Version D**.

| Folder | Plate (W x H x T) | Hands | Notes |
|---|---|---|---|
| `Version D - big hands (plate 46x25)` | 46.0 x 25.0 x 3.0 mm | 17 mm tall, lip covers 5.0 mm of the plate face per side | Recommended. Biggest hands, plate rises 8 mm above them for an easy grip |
| `Version C - top slit (plate 44x24)` | 44.0 x 24.0 x 3.0 mm | 15 mm tall, lip covers 4.4 mm per side | Slimmer hands and a slightly smaller plate |
| `Version A`, `Version B` | 44.8 x 25 / 47 x 24 mm | Front-loaded: lift the plate and pull it forward | Superseded. The plate enters from the front and the hands do not enclose it |
| top level files | 42.0 x 25.0 x 3.0 mm | None: push-fit pocket with friction nubs | Version 1, kept for reference |

Each version folder has the same files:

| File | What it is |
|---|---|
| `Lamp body - nameplate slot.3mf` | Bambu Studio project, same structure as the original (rear cable-hole negative part kept) |
| `Lamp body - nameplate slot.stl` | Same body for any slicer, with the 5 mm rear cable hole already cut in |
| `Nameplate.3mf` / `Nameplate.stl` | Blank plate, print flat, add the name in your slicer |
| `Preview - *.png` | Renders (including one with the plate above the slit) and cross-sections |
| `Verification report.txt` | All measurements and mesh checks |

## How the plate is held (Versions C and D)

The plate stands in front of the belly, leaning back 12 degrees, on a small footing that rests on the lap. It is backed by a flat board that hides behind it. Each hand is a chunky fist in front of one side edge of the plate. A slit runs down the inside of each hand, open at the top. The front wall of the slit, the lip, covers the plate's face by 4.4 mm (C) or 5.0 mm (D) per side.

- **Fit it:** hold the plate above the lamp with its two lower corners over the two slits. Lower it straight down, following the slope of the belly, until it stops on the footing.
- **Remove it:** lift it straight up and out. It slides up freely.
- The plate cannot fall forward, because the lips are in front of it. It cannot tip back, because the board is behind it.
- Clearance is 0.20 mm per side and 0.3 to 0.4 mm in front of the lips.
- No glue, nubs or supports are needed. Plate and lamp both print in their normal orientation.

## Checks (digital only, not yet test-printed)

Both C and D, from `Verification report.txt`:

- **Top connector grooves:** unchanged. The surface above z = 27 mm deviates 0.00 um from the original in both directions. The openings at z = 24, 28, 29.5, 30.5 and 31.8 mm are identical, and the two small grooves keep their 16.806 mm centre distance.
- **Rest of the lamp:** identical to the original outside the nameplate zone, 0.00 um.
- **Fit:**
  - The plate and body do not overlap when seated.
  - The path straight up is free over 60 mm.
  - Every push on the seated plate hits something: forward 0.8 mm, back 0.5 mm, down 0.5 mm, and sideways 0.5 mm either way.
  - A half-way raised plate cannot be pulled forward out of the hands.
- **Mesh:** body and plate are watertight with no non-manifold edges, as built and again after reloading the exported STL and 3MF.
- **Hand strength:** the front lip is at least 2.7 mm thick (C) or 2.9 mm (D). The outer wall of each hand is at least 6.6 mm thick.
- **Printability:** the new surfaces add only 28 mm2 (C) and 37 mm2 (D) of overhang steeper than 45 degrees. These are facets under 0.7 mm2 each, at a hairline crevice under the board and where the footing meets the belly. The original body already has about 186 mm2 of overhang in the same area. No supports are needed in practice, but print one body to confirm.

## Differences from the original

- The clasped fists sat inside the nameplate area and were removed. The lamp is 62.5 mm deep instead of 64.1 mm. Width (81.0 mm) and height (64.1 mm) are unchanged.
- The two forearms and shoulders stay as they were. The hands, board and footing are new.
- The small bottom plug disc in the original file is merged into the body.

## Printing

- Lamp body: same orientation as the original (flat base on the bed).
- Nameplate: flat, 0.2 mm layers, no supports. Add the name as raised text of 0.6 to 1.0 mm, or as a colour change.
- Too tight: scale the plate 99.5%. Too loose: scale 100.5%.

## Licence

Based on "Loopy Lamp - In Love" by 4ma Lab under the Standard Digital File License. The modified body files are for personal use only; check 4ma Lab's terms before sharing or selling them.
