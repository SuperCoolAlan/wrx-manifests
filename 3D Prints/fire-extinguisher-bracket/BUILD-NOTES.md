# Fire Extinguisher Bracket — H3R HalGuard 2.5 lb crossbar

**Project:** Printed crossbar that carries the extinguisher's stock steel bracket. Bolts to the car at both ends (M10), the steel bracket bolts to a flat plate in the middle (M6 through-bolts, lock nuts).
**Source:** Fusion 360 — **"Fire ext bracket v4 (draft)"**, Default Project. Started from `~/Downloads/Fire_ext_bracket_3.STEP` (SolidWorks 2025 export, stamped "RA v3").
**Material:** ASA. Print on its side so layers run along the bar.

> This one lives in Fusion, not OpenSCAD — git has only these notes. The timeline is the design history.

---

## Coordinate frame (Fusion model)

- **X** along the bar, `X=0` at its centre. End slots at **X = ±211.5** (423 c-c).
- **Z** up, `Z=0` = underside of the end tabs (the mounting plane).
- The bar is a ~7mm plank tilted ~38°; the **mount face** normal is `(0, −0.616, 0.788)`.
- **u** = up-slope direction in the mount face `(0, 0.788, 0.616)`. `u=0` is the mount-strip centreline, through `(y −2.2, z 22.65)`.

## Extinguisher + steel bracket

| Item | Value | Source |
|---|---|---|
| Extinguisher | H3R HalGuard 2.5 lb (HG250 series) | Alan — confirm exact P/N on box ("Pro"?) |
| Gross weight | 5.4 lb (2.45 kg) | H3R install sheet |
| Body diameter | 3.0 in (76.2 mm) | H3R install sheet |
| Height / width | 14.8 in (375.9 mm) / 5.0 in (127.0 mm) | H3R install sheet; some retailers say 17 in |
| Steel bracket | Curved-channel spine, forked tabs at valve end, 2 over-centre straps; nothing protrudes on the back | Alan, at the bracket 2026-12-01 |
| Spine holes | top: pair + 1 centreline · middle: pair · bottom: diamond of 4 (its side holes = 3rd pair) | photo 2026-12-01 |
| Hole Ø | **6 mm** — M6 passes as-is, no drilling | calipers |
| Pair c-c | **24 mm** (30 outside − 6) | calipers |
| Row spacing | **62 / 62 mm** (68 outside − 6) | calipers |
| Steel thickness | **1.25 mm** | calipers |
| Spine size | photo-scaled ~241 long, pairs ~47 / ~110 / ~175 from the fork — **Alan says these are wrong; re-tape** | photo |
| Bolts | **M6 × 25** button/flange head inside the channel, washers both sides, M6 nyloc on the back (10 + 1.25 + 3.2 + 6 + 2 threads ≈ 22.5) | calc |
| Spine back | **Flat, nothing protrudes** — flat plate needs no saddle or relief cuts | Alan, straightedge 2026-12-01 |

Bottle lies **along the bar** (spine runs in X), clocked so nozzle/handle/gauge point sideways, not at the floor. **Valve toward +X = driver side**, handle tip 20 mm in from the driver-end tab — driver unlatches and lifts it out from the top. Label sits at the passenger (−X) end. Bottle **376 mm** tip to base (Alan, tape); the spine grabs the neck end, so most of the bottle hangs past the spine's bottom end.

## Decisions

- **M6 through-bolts + nyloc**, into **pairs** of spine holes (4–6 bolts), not the 3 centreline holes — Alan wants redundancy if one fails. M6 because the steel holes are 6 mm: no drilling the bracket.
- Steel strap/bracket does the holding; the print is the adapter. ASA plastic alone won't pass tech.
- Bolt the steel bracket to the bar **on the bench first**: the lower-row nuts sit ~9mm above the floor plane — room for the nut, not a socket.

## v4 draft — what's in the timeline

| Feature | Detail |
|---|---|
| `gusset wedge` + mirror | Fills under the plank where it twists into the tabs, X 165→195. Old weak neck. |
| `thick tabs` | End tabs 4 → **8mm** (`tab_t`) |
| `M10 slots` | Recut through the thick tabs: 11mm wide, 2mm travel |
| `remove RA v3` / `label asandov v5` | Old engraving healed out; "asandov v5" 5mm tall, 0.5mm deep, X −138…−102 (passenger end) |
| `remove M5 holes` | Original 2× M5 counterbored holes healed out |
| `mount plate` | **10mm** thick, flush with mount face, 160 × 50, centred X 34 (spans −46…114); `floor clip` trims anything below Z=0 |
| `M6 row A/B/C` + `nut spot row A/B/C` | Ø6.5 pairs at X 96 / 34 / −28, 24 c-c (verified off the cut bores); Ø18 spot-face on the back. Suppress a row's two features to go 6 → 4 holes |
| `rib 1–4` (`rib profile`) | 6mm gussets under the plate's up-slope overhang at X −43 / 3 / 65 / 111 — plate ends + midway between rows, so nut/socket access is clear (checked). Hang `rib_drop` 16mm below the overhang edge and tie into the bar underside. Rebuild them after moving the plate |
| `long rib` + `socket clearance` | 5mm rib down the overhang's outer edge, full plate length, tied into ribs 1–4 — boxes the overhang for torsion (bottle mass twists the bar). Ø20 × 40 arches cut along each **upper** bolt axis for socket + extension (path checked clear). Nuts stay wrench-tightened from behind, not captive: nyloc torque would spin in plastic (Alan) |
| `centre rib` | 5mm fin **perpendicular to the bar face**, on the bar centreline (between the hole pairs), 20mm deep below the mount face, X −170…170 — runs straight through under the plate and into both end gussets. Pairs at ±12 leave ~0.5mm to the nut seats; all 12 socket paths re-checked clear |
| `joint flange` / `joint bolts` / `joint split` / `joint key` | Split at **X 65** (`split_x`) to fit the bed. Solid flange X 55–75 (`flange_t` 10 each side) on the back, out to y 37. **2× M6 × 30 along X** at (y 21, z 7) and (y 30.5, z 20), with r 6.5 nut/head clearance checked both sides. 8 mm square key (`key_w`, 6 mm long `key_len`) on the passenger half into a +0.15 per side socket (`key_clr`) in the driver half. Glue the faces (Weld-On 3) **and** bolt; the steel spine also bridges the cut (rows 34/−28 vs 96) |

Result (2026-12-01, all ribs): 1 shell, 199.6 cm³, bbox 448 × 46 × 38mm (original 448 × 31 × 28).
Split (2026-12-04): passenger 295 × 58.9 × 38 (139.3 cm³), driver 159 × 58.9 × 38 (74.7 cm³). One piece (448) doesn't fit the H2S (340 × 320) or H2D (350 × 320) bed at any angle.

## User parameters

| Name | Value | Status |
|---|---|---|
| `tab_t` | 8 mm | drives model |
| `gusset_x0` / `gusset_x1` | 165 / 195 mm | drives model |
| `label_depth` | 0.5 mm | drives model |
| `plate_t` | 10 mm | drives model |
| `slot_x`, `slot_w`, `slot_len`, `tab_r` | 211.5 / 11 / 2 / 12.5 mm | **not linked** — slot sketch is hard-coded |
| `pair_s` | 24 mm | calipered |
| `row_a_x` / `row_b_x` / `row_c_x` | `plate_xc + 62` / `plate_xc` / `plate_xc − 62` | calipered spacing |
| `plate_len` | 160 mm | 124 span + margin |
| `plate_w` / `plate_uc` | 50 / 0 mm | |
| `bottle_len` | 376 mm | Alan, tape |
| `valve_h` | 60 mm | spine fork → handle tip (valve alone ~40), Alan tape |
| `tip_x` | +204 mm | handle tip 20mm in from the driver-end tab |
| `plate_xc` | `tip_x − valve_h − 110 mm` = 34 | **110 (fork → middle row) is a photo estimate — [MEASURE]** |
| `bolt_d` / `nut_spot_d` | 6.5 / 18 mm | M6 |

**Plate, holes and nut spots were script-built from parameter values at creation time** — editing `pair_s`, `row_*`, `plate_w/len/xc/uc` does NOT move them. To apply new values: delete the timeline from `plate top` onward and re-run the plate/holes script.

## Still to measure / decide

1. **Fork → nearest hole-pair centre** and **overall spine length** (tape) — photo-scaled values were wrong
2. Latched **buckle overhang** each side — clearance to the end tabs
3. What the **423mm-c-c ends bolt to** (seat rails / floor / cage) — confirms the end spacing
4. Bolt-head clearance to the bottle past the rubber pads

## Open items

- [ ] **First attempt** = Fusion "Fire ext bracket v4 (draft)" saved 2026-12-01 (label reads v5). Feet may need extending (taller standoff) so the bar clears the seat — check at the test fit

- [x] Regenerate plate + holes with measured pattern (2026-12-01)
- [x] Ribs under the plate overhang (2026-12-01)
- [ ] Fillets at wedge/tab junction
- [ ] Wedge stops 7mm below the mount face — cosmetic step, raise flush if wanted
- [ ] Check M10 socket clearance beside the slot (wedge ends ~15mm from slot)
- [ ] Link slot sketch to `slot_*` params
- [x] Export STL (2026-12-04, gitignored): one-piece `fire-ext-bracket-v5.stl` is too long for the bed. Print `fire-ext-bracket-v5-split-passenger.stl` + `-driver.stl`
- [ ] Print test in PLA (printing on the H2D 2026-12-04: 0.28mm, 2 walls, 10% grid), final in ASA. Assembly: key in, glue the faces, 2× M6 × 30 + washers + nyloc through the flange, then fit the steel bracket

## Fusion API notes (for scripting via MCP)

- `sketches.add(face)` projects the face's edges → wrong `profiles.item(0)`. Use `addWithoutEdges`.
- Flatten `modelToSketchSpace()` points to z=0 or profiles won't close.
- After a cut, re-finding "the top face" by area can grab the back face; sketch on a **construction plane** instead (`plate top`, `plate back` exist).
- A feature named the same as its sketch gets `(1)` appended.
- A script that throws rolls back every feature it made.
