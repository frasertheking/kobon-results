# Forty lines, 500 triangles

Arrangement from Fraser King's Kobon triangle search, found December 19, 2026. Both prints are landscape, 36 × 24 inches (914.4 × 609.6 mm), with a 3:2 aspect ratio. For smaller prints, 24 × 16 and 18 × 12 inches retain the proportions.

## Prints

- **01 Nocturne** shows 448 of the 500 triangular faces in the large panel, 415 of them complete. The first panel at right shows the extent of all 776 crossings. The two closer views correspond to the numbered rectangles. Magnifications are rounded relative to the full-view panel. The colors follow the directions of the faces around the center.
- **02 Spectrum** uses the same coordinates, turned by 60 degrees relative to Nocturne and cropped to show 400 complete triangles plus 36 partially visible ones. The small drawing in the footer shows the full extent of the 40 lines' crossings. The colors are decorative.

The count 500 applies to the complete arrangement in each print. Many crossings are too close to resolve in the full view, which is why the main panels are enlargements. Every filled shape is one of the 500 faces found by the exact counter; nothing is drawn by eye.

The 40 lines cross in 776 points rather than 780, because the arrangement has two points where three lines meet. Both lie outside the large panels and inside the full-view panel.

## For the printer

Use the one-page PDF at actual size. The PDF and SVG are vector artwork with outlined type. The PNGs are screen previews. Colors are RGB. No crop marks or extra bleed are included. Ask for a proof on the selected paper. For a full-bleed trim, extend only the solid background beyond the sheet, leaving the artwork at its original size. Nocturne uses #070F22 at the edges and Spectrum uses #FBF3E3.

## Verification

The posters are drawn from [certificates/n40_500.json](../../certificates/n40_500.json): integer coefficients ax + by + c = 0 of at most 47 bits. Each filled triangle is a face returned by the exact counter, and only its position on the page is floating point. To check the count yourself, run `python3 verify.py certificates/n40_500.json` from the repository root.
