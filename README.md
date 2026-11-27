# thread-calculator
# Thread Calculator

A single-file, phone-friendly thread calculator. One `index.html`, no build step, no dependencies except an optional Google Font (falls back to system fonts offline).

- **Live site:** https://aakash1810.github.io/thread-calculator/
- **Repo:** https://github.com/aakash1810/thread-calculator (public, GitHub Pages from `main` / root)
- **Owner:** aakash1810
- **Original build:** Claude, 2026-11-27

## How to update it

1. Paste this README into a Claude chat and describe the change.
2. Claude edits `index.html` and sends it back.
3. In the GitHub repo: **Add file → Upload files**, upload the new `index.html`, commit to `main`. Pages redeploys in about a minute.
4. On the phone, refresh the page (or remove and re-add the home-screen shortcut if it looks stale).

Claude cannot push to this repo directly (GitHub access was refused), so uploads are manual.

## Features

### Look up size tab
- Systems: **Metric**, **Unified (inch)**, **NPT**, **NPTF**, **BSPP (G)**, **BSPT (R/Rc)**.
- Metric: M1 to M48, coarse and fine. Unified: #0 to 2", UNC and UNF.
- Shows major dia., pitch (and TPI), minor dia. for bolt (root) and tapped hole, pitch dia., thread depth, and 75% / 60% tap drills with nearest standard drill and actual % thread.
- **Show first mm / inch toggle:** the chosen unit is the big value (orange on key rows); the other unit is small underneath. Defaults: mm for Metric, BSPP, BSPT; inch for Unified, NPT, NPTF.
- **Tolerance limits:**
  - Metric: bolt 6g and nut 6H (major, pitch, minor dia.).
  - Unified: class switch 2A/2B or 3A/3B.
- Pipe threads:
  - NPT: pipe OD, E0, E1, E2, major/minor at small end, L1, L2, thread height, typical tap drill.
  - NPTF (Dryseal): same, with thread height range and tap drill with and without reamer.
  - BSPP: major, minor, pitch dia., depth, ~80% tap drill.
  - BSPT: values at gauge plane, gauge length, approximate pre-drill.

### Find from measurement tab
- Enter any of major dia., minor dia., pitch (mm) or TPI, in mm or inch.
- Lists up to 6 closest threads across all systems with deltas and a "Close fit" / "Rough" badge. Tap a result to open its full details.
- Example values (9.9 mm major, 1.5 mm pitch) are pre-filled.

## Formulas and data sources

- **60° basic profile (Metric, Unified):** pitch dia = d - 0.649519P; bolt minor = d - 1.226869P; hole minor = d - 1.082532P; tap drill = d - (0.974279P at 75%, 0.779423P at 60%).
- **Metric 6g/6H (ISO 965-1):**
  - Fundamental deviation es for position g from a table by pitch.
  - Major dia. tolerance Td = 180P^(2/3) - 3.15/sqrt(P).
  - Pitch dia. tolerance Td2 = 90 P^0.4 d^0.1, using the geometric mean of the diameter range.
  - Internal pitch tolerance TD2 = 1.32 x Td2.
  - Hole minor tolerance TD1 from a table by pitch.
  - Tolerances are rounded to the ISO R40 series.
  - Checked against published M24x3, M8x1.25 and M10x1.5 values.
- **Unified 2A/2B, 3A/3B (ASME B1.1):**
  - Td2(2A) = 0.0015 D^(1/3) + 0.0015 sqrt(LE) + 0.015 P^(2/3), with LE = D.
  - 2A allowance = 0.3 x Td2; 3A has no allowance.
  - 3A pitch tolerance = 0.75 x Td2; 2B = 1.3 x Td2; 3B = 0.975 x Td2.
  - Major dia. tolerance = 0.060 P^(2/3).
  - Hole minor tolerance: 0.25P - 0.40P^2 for D 0.25" to 1.5"; for D < 0.25": 0.05P^(2/3) + 0.03P/D - 0.002; 3B = 0.75 x 2B.
  - Checked against published 1/4-20 2A/2B/3A/3B.
- **NPT / NPTF:** dimensions from ASME B1.20.1 and B1.20.3 (E0, L1, L2, OD, TPI); taper 1:16 on diameter; NPT thread height 0.8P; NPTF uses mid of published min/max height. Tap drills are typical chart values.
- **BSP:** ISO 228-1 (parallel) and ISO 7-1 (taper), 55° Whitworth, h = 0.640327P, minor = major - 2h, pitch dia. = major - h. BSPP tap drill uses ~80% engagement.

## Known limits and gaps

- 6g/6H not calculated for M1 to M1.4 (ISO uses 5H/6h there) or pitches under 0.35 mm.
- Unified hole minor limit not calculated above 1-1/2".
- BSP tolerance classes A/B are not included.
- BSPT pre-drill and NPT tap drills are approximate chart values. Confirm with the tap supplier's chart before cutting.
- Acme and other thread forms are not included (clearance rules not verified).
- Values are theoretical. Check the drawing or Machinery's Handbook for production work.
- NPTF 1" and larger use 11.5 TPI (one source printed 12, which looked like a typo).

## Ideas for later

- Acme / trapezoidal threads.
- More tolerance classes (4g/5H, 6e/6f, 1A/1B).
- BSP class A/B tolerances.
- Save favourite threads, or a copy-results button.

## Prompt to give Claude when asking for changes

> I have a single-file thread calculator (`index.html`, hosted on GitHub Pages at aakash1810.github.io/thread-calculator). The README above describes what it does and how it is built. I will attach the current `index.html`. Please make this change: ...
