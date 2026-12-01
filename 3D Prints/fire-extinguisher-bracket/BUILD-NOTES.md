# Fire Extinguisher Bracket — H3R HalGuard 2.5 lb crossbar

**Project:** Printed crossbar that carries the extinguisher's stock steel bracket. Bolts to the car at both ends (M10), the steel bracket bolts to a flat plate in the middle (M8 through-bolts, lock nuts).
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
| Steel bracket | Stock vehicle bracket: curved spine, top lip, 2 over-centre straps | Alan's photo, 2026-11-30 |
| Spine holes | top: pair + 1 centreline · middle: pair · bottom: diamond of 4 | photo — **no dimensions yet** |

Bottle lies **along the bar** (spine runs in X): the original 108mm-apart centreline holes can't fit across a spine.

## Decisions

- **M8 through-bolts with Alan's lock nuts**, into **pairs** of spine holes (4–6 bolts), not the 3 centreline holes — Alan wants redundancy if one fails.
- Steel strap/bracket does the holding; the print is the adapter. ASA plastic alone won't pass tech.
- Bolt the steel bracket to the bar **on the bench first**: the lower-row nuts sit ~9mm above the floor plane — room for the nut, not a socket.

## v4 draft — what's in the timeline

| Feature | Detail |
|---|---|
| `gusset wedge` + mirror | Fills under the plank where it twists into the tabs, X 165→195. Old weak neck. |
| `thick tabs` | End tabs 4 → **8mm** (`tab_t`) |
| `M10 slots` | Recut through the thick tabs: 11mm wide, 2mm travel |
| `remove RA v3` / `label asandov v4` | Old engraving healed out; new text 8mm tall, 0.5mm deep, X 92–148 |
| `remove M5 holes` | Original 2× M5 counterbored holes healed out |
| `mount plate` | **10mm** thick, flush with mount face, 150 × 50, centred X −17.5; `floor clip` trims anything below Z=0 |
| `M8 row A/B/C` + `nut spot row A/B/C` | Ø8.5 pairs, Ø22 spot-face on the back. Suppress a row's two features to go 6 → 4 holes |

Result: 1 shell, 167.5 cm³, bbox 448 × 46 × 38mm (original 448 × 31 × 28).

## User parameters

| Name | Value | Status |
|---|---|---|
| `tab_t` | 8 mm | drives model |
| `gusset_x0` / `gusset_x1` | 165 / 195 mm | drives model |
| `label_depth` | 0.5 mm | drives model |
| `plate_t` | 10 mm | drives model |
| `slot_x`, `slot_w`, `slot_len`, `tab_r` | 211.5 / 11 / 2 / 12.5 mm | **not linked** — slot sketch is hard-coded |
| `pair_s` | 25 mm | **[MEASURE] placeholder** |
| `row_a_x` / `row_b_x` / `row_c_x` | 36.5 / −17.5 / −71.5 mm | **[MEASURE] placeholder** (A, C = old M5 spots) |
| `plate_w` / `plate_len` / `plate_xc` / `plate_uc` | 50 / 150 / −17.5 / 0 mm | **[MEASURE] placeholder** |
| `bolt_d` / `nut_spot_d` | 8.5 / 22 mm | set |

**Plate, holes and nut spots were script-built from parameter values at creation time** — editing `pair_s`, `row_*`, `plate_w/len/xc/uc` does NOT move them. To apply new values: delete the timeline from `plate top` onward and re-run the plate/holes script.

## Tomorrow — measure on the steel bracket (mm, calipers)

1. Spine **width**, **length**, and **bow** of the back (straightedge across, gap at centre)
2. Spine **thickness** → bolt length (est. M8 × 25–30: 10 plate + spine + washers + nyloc)
3. **Hole Ø**, and every hole's position from the top lip: pair c-c → `pair_s`; row spacing → `row_*_x`
4. **Strap positions** — plate/ribs must not sit under a strap
5. Latched **buckle overhang** each side — clearance to the end tabs
6. Bottle **orientation** on the slope (valve up- or down-slope), gauge visible
7. What the **423mm-c-c ends bolt to** (seat rails / floor / cage) — confirms the end spacing

## Open items

- [ ] Regenerate plate + holes with measured pattern
- [ ] **Ribs under the plate** — the up-slope hole of each pair is in the overhang, 10mm plastic with nothing beneath
- [ ] Saddle or pads to match the spine's curved back (else bolting bends the steel)
- [ ] Fillets at wedge/tab junction
- [ ] Wedge stops 7mm below the mount face — cosmetic step, raise flush if wanted
- [ ] Check M10 socket clearance beside the slot (wedge ends ~15mm from slot)
- [ ] Link slot sketch to `slot_*` params
- [ ] Export STL → this folder, print test in PLA, final in ASA

## Fusion API notes (for scripting via MCP)

- `sketches.add(face)` projects the face's edges → wrong `profiles.item(0)`. Use `addWithoutEdges`.
- Flatten `modelToSketchSpace()` points to z=0 or profiles won't close.
- After a cut, re-finding "the top face" by area can grab the back face; sketch on a **construction plane** instead (`plate top`, `plate back` exist).
- A feature named the same as its sketch gets `(1)` appended.
- A script that throws rolls back every feature it made.
