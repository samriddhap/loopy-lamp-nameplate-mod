# Loopy Lamp: removable nameplate slot

A modified lamp body for the "Loopy Lamp - In Love" by 4ma Lab. The heart-shaped groove is replaced by a rectangular slot that holds a separate, removable PLA nameplate, so one printed lamp can take many different names.

## Files

| File | What it is |
|---|---|
| `Lamp body - nameplate slot.3mf` | Bambu Studio project, same structure as the original (rear cable-hole negative part kept) |
| `Lamp body - nameplate slot.stl` | Same body for any slicer, with the 5 mm rear cable hole already cut in |
| `Nameplate.3mf` / `Nameplate.stl` | Blank plate, print flat, add the name in your slicer |
| `Preview - *.png` | Renders and cross-sections of the fit |
| `Verification report.txt` | All measurements and mesh checks |
| `README - fit and print notes.txt` | Fit tuning and print notes |

## Slot and plate

- Plate: 42.0 x 25.0 x 3.0 mm, 2 mm corner radius (42.6 mm wide over the nubs)
- Slot: 42.4 x 25.4 mm (0.20 mm clearance per side), floor leans back 12 degrees
- Four small nubs on the plate's side edges give a light 0.1 mm squeeze per side
- The plate slides straight in and out from the front; pry it out with a fingernail at the half-round notch at the bottom centre
- The slot roof is angled about 38 degrees, so it prints without support

## Checks (digital only, not yet test-printed)

- Top connector grooves: unchanged, 0.00 um deviation against the original, same 16.806 mm centre distance
- Everything outside the slot area: identical to the original
- Plate and body: no overlap except the four nubs, insertion path clear
- Body and plate are watertight with no non-manifold edges; no new overhang steeper than 45 degrees

## Differences from the original

- The clasped fists sat inside the slot footprint and were removed, so the lamp is 61.9 mm deep instead of 64.1 mm. Width (81.0 mm) and height (64.1 mm) are unchanged.
- The small bottom plug disc in the original file is merged into the body.

## Printing

- Lamp body: same orientation as the original (flat base on the bed)
- Nameplate: flat, 0.2 mm layers, no supports; name as raised text 0.6 to 1.0 mm or a colour change
- Too tight: sand the nubs or scale the plate 99.5%. Too loose: scale 100.5%.

## Licence

Based on "Loopy Lamp - In Love" by 4ma Lab under the Standard Digital File License. The modified body files are for personal use only; check 4ma Lab's terms before sharing or selling them. This repository is private for that reason.
