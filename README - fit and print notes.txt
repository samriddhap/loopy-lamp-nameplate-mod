LOOPY LAMP - removable nameplate slot (modified from "Body without logo with hole.3mf")
=========================================================================================

FILES
  Lamp body - nameplate slot.3mf   Bambu Studio project, same structure as your original (the rear cable-hole
                                   "Generic-Cylinder" negative part is kept). Only the lamp mesh was replaced.
  Lamp body - nameplate slot.stl   Same body for any slicer. The rear cable hole (5 mm) is already cut into this one,
                                   because an STL cannot carry a negative part.
  Nameplate.3mf / Nameplate.stl    Blank plate, ready to print flat. Add the name in the slicer (see below).
  Preview - *.png                  Renders and cross-sections of the fit.
  Verification report.txt          All measurements and mesh checks.

SLOT AND PLATE
  Plate            42.0 x 25.0 x 3.0 mm, 2 mm corner radius (42.6 mm wide over the nubs)
  Slot             42.4 x 25.4 mm  (0.20 mm clearance per side), floor leans back 12 degrees from vertical
  Snug fit         four small half-round nubs on the plate's side edges, 0.3 mm proud = 0.1 mm interference per side
  Taking it out    pry with a fingernail in the half-round notch at the bottom centre; the plate slides straight out
                   along the front (nothing overhangs it), so it also slides straight in.
  Ceiling          the slot roof above the plate is angled about 38 degrees, so it prints without support.

TOP CONNECTOR GROOVES: untouched. Measured against the original file: 0.00 micrometre deviation on every surface above
z = 21 mm, same opening areas and centres at five heights, same 16.806 mm centre-to-centre distance.

PRINTING
  Lamp body   Print in the same orientation as the original (flat base on the bed). The slot adds no unsupported
              overhang (0.00 mm2 steeper than 45 degrees); any supports needed are the same ones the original arms need.
  Nameplate   Print flat, 0.2 mm layers, no supports. Put the name on the front (the top face as sliced) as raised text
              0.6 to 1.0 mm high, or change filament at a layer height for a two-colour plate. Keep text inside about
              38 x 21 mm so the slot walls do not cover it.
  Fit tuning  Too tight: sand the four nubs, or scale the plate 99.5% in X/Y. Too loose: scale 100.5%, or add a thin
              strip of tape on the back. Printers differ, so print one plate and test it before making a batch.
  Slicing     Bambu Studio keeps the old preview picture inside the 3MF until you re-slice and save.

NOT CHANGED BY THIS EDIT: everything outside the slot area (checked point by point against the original), the base,
the width (81.0 mm) and height (64.1 mm). The depth is now 61.9 mm instead of 64.1 mm because the clasped fists, which
were the most forward part of the body, sit inside the slot footprint and had to go.

LICENCE: the base model is "Loopy Lamp - In Love" by 4ma Lab under the Standard Digital File License. Keep the modified
body files for your own use; check 4ma Lab's terms before selling lamps made from them.
