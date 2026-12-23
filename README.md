# Loopy Lamp: removable nameplate slot

A modified lamp body for the "Loopy Lamp - In Love" by 4ma Lab. The heart-shaped groove is replaced by a rectangular nameplate that the lamp's hands hold, so one printed lamp can take many different names.

There are three variants. **Start with Version A.**

| Folder | Plate (W x H x T) | How it is held | Notes |
|---|---|---|---|
| `Version A - bigger hands (plate 44.8x25)` | 44.8 x 25.0 x 3.0 mm | The hands overlap the plate face by 2.4 mm per side | Recommended. Plate proportions are closest to the reference photo (about 1.8 : 1) |
| `Version B - wide plate (plate 47x24)` | 47.0 x 24.0 x 3.0 mm | The hands overlap the plate face by 2.0 mm per side | Wider, flatter plate, slimmer hands |
| top level files (`Lamp body - nameplate slot.*`, `Nameplate.*`) | 42.0 x 25.0 x 3.0 mm | Push-fit in a pocket with four friction nubs, no hands over the plate | Version 1, kept for reference. The clasped fists were removed |

Each version folder has the same files:

| File | What it is |
|---|---|
| `Lamp body - nameplate slot.3mf` | Bambu Studio project, same structure as the original (rear cable-hole negative part kept) |
| `Lamp body - nameplate slot.stl` | Same body for any slicer, with the 5 mm rear cable hole already cut in |
| `Nameplate.3mf` / `Nameplate.stl` | Blank plate, print flat, add the name in your slicer |
| `Preview - *.png` | Renders and cross-sections |
| `Verification report.txt` | All measurements and mesh checks |

## How the plate is held (Versions A and B)

The plate stands in front of the belly, leaning back 12 degrees, and rests on the lap. A groove behind each hand takes the plate's side edge, and each hand has a small lip that covers the front of the plate's lower corners. The plate cannot fall forward, and no glue, nubs or friction are needed.

- **Fit it:** hold the plate in front of the belly, about 9 mm higher than its final position (A: 8.9 mm, B: 8.4 mm). Push it back against the slot floor. Its top edge goes into the head room above the slot. Then slide it down until it stops.
- **Remove it:** slide it up until it stops, then pull it straight forward.
- Clearance is 0.20 mm per side, and the lips stand 0.3 to 0.4 mm clear of the plate face.
- A half-round notch at the bottom centre of the slot gives a fingernail a place to start.
- The roof of the head room leans about 47 degrees from horizontal, so it prints without support.

## Checks (digital only, not yet test-printed)

Both versions:
- Top connector grooves: unchanged. The surface above z = 27 mm deviates 0.00 um from the original, the openings at z = 24, 28, 29.5, 30.5 and 31.8 mm are identical, and the two small grooves keep their 16.806 mm centre distance.
- Everything outside the slot area (including a small sealed crevice behind the lower corners): identical to the original, 0.00 um.
- Plate and body do not overlap when seated. The path (lift, pull forward 40 mm, and back) is free. Pushing the seated plate forward is blocked by the hands.
- Body and plate are watertight with no non-manifold edges.
- No new overhang steeper than 45 degrees. The thinnest wall outside the groove is 2.1 mm in A (about 1 mm in B at the very bottom tip of the hand lips).

Differences between them are in each folder's `Verification report.txt`.

## Differences from the original

- The clasped fists sat inside the slot footprint and were removed, so the lamp is 61.9 mm deep instead of 64.1 mm. Width (81.0 mm) and height (64.1 mm) are unchanged.
- The small bottom plug disc in the original file is merged into the body.

## Printing

- Lamp body: same orientation as the original (flat base on the bed). No supports are needed for the new features.
- Nameplate: flat, 0.2 mm layers, no supports; name as raised text 0.6 to 1.0 mm or a colour change.
- Too tight: scale the plate 99.5%. Too loose: scale 100.5%.

## Licence

Based on "Loopy Lamp - In Love" by 4ma Lab under the Standard Digital File License. The modified body files are for personal use only; check 4ma Lab's terms before sharing or selling them. This repository is private for that reason.
