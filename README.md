# Tornado Room

Live construction blueprint and field documentation for a CMU block basement being converted into a tornado shelter (lower level) and utility room / tiny home (upper level).

**Live site → [tornadoroom.vercel.app](https://tornadoroom.vercel.app)**

> **PHASE 2 · CABINETRY (Rev 24, 2026-08-05).** Phase 1 (foundation + floor + walls) is built.
> The app now centers on the next phase: the **cabinet-stair combo** — a storage staircase in the
> NE corner of the main room climbing to the loft, with the kitchenette folded into it — integrated
> from the separate **Cabinets** project. Retired with Phase 1: anchor-bolt layer, construction
> checklist, cost estimate, and the typical-rafter section (as-built roof differs). The roof plan
> overlay is kept as a reference layer, off by default.

---

## What's here

| File | Purpose |
|---|---|
| `foundation-blueprint.html` | Interactive, to-scale floor plan — parametric geometry engine, layer toggles, self-check |
| `stair-cabinet-plan.html` | **Phase 2** — cabinet-stairs to the loft: elevations, plan, box breakdown A–I, cut lists (from the Cabinets project) |
| `sill-plate-cutlist.html` | Auto-generated sill plate cut list from the same geometry model |
| `window-detail.html` | Window rough opening detail / installation reference |
| `kitchenette-detail.html` | ⚠ SUPERSEDED by the cabinet-stairs — kept for reference |
| `plumbing-detail.html` | Bath plumbing rough-in detail |
| `measurements.md` | Raw field measurements by wall, updated as taken |
| `assets/` | Cabinet-stairs concept sketches |
| `images/` | Site photos |

## Foundation facts

- **Shape**: Rectangular ~10 ft × 20 ft (exterior out-to-out)
- **Construction**: CMU (concrete masonry unit) block, 8" nominal / 7⅝" actual
- **Openings**: Door (east wall), window (north wall), patio door 6' (south wall), door (west wall)
- **Datum**: All wall lengths are **exterior**, out-to-out of CMU. Interior clear is derived.
- **Scale**: 2.5 px = 1 inch in plan view

## Blueprint layers (all toggleable)

- **Anchor Bolts** — IRC R403.1.6 layout (≤72" OC, ≤12" from ends), avoiding openings
- **Sill Plates** — 2×6 PT laid flat, flush to exterior face
- **Rim / Box Sill** — 2×8 on edge, flush to exterior
- **Field Joists** — 2×8 @ 16" OC, bearing on sill
- **Subfloor** — ¾" T&G panels, staggered, numbered cut sequence
- **Wall Framing** — 2×6 studs @ 16" OC, 3-stud corner posts, double top plate
- **Openings** — Windows + doors with swing arc
- **Dimensions** — Full perimeter + detail dims
- **Wood Stove** — Lower-level (basement) stove on the EAST wall (north of the E door): footprint, hearth pad, and a straight-up Class-A chimney that exits near the high ridge (framed floor opening → upper level → roof)
- **Laundry** — Lower-level (basement) washer + dryer, side-by-side on the WEST wall near the north corner (footprint only; drawn below the floor deck)

## South patio

10 ft × 10 ft on-grade concrete slab off the south wall, centered at the south door. 4" slab on 4" compacted gravel, control-joint cross, ½" isolation joint at the foundation, ¼"/ft slope away. ~1.4 cu yd concrete. Shown as a toggleable layer.

## Rev log

| Rev | Date | Notes |
|---|---|---|
| 33 | 2026-08-11 | **OLD STEPS CORRECTED — same height as the old foundation.** Field feedback: the four existing concrete steps at the E-end door were drawn backwards in Rev 32 (climbing UP to grade). Corrected so they **DESCEND heading east from the E door down to the old-5'-foundation / pit-floor level (≈−60")** — the riser is now solved so the bottom step lands exactly on that level (≈9⅜" ±EST, was a flat 7" placeholder). Fixed in the hallway elevation (`#hallway-elev-root`), the always-visible as-built plan (`◂ DN` label, was `UP ▸`), and the self-check NOTE. No invariant count change (65/67, same two pre-existing cabinet flags). Checklist §7 updated. |
| 32 | 2026-08-09 | **E-END DOOR + OLD CONCRETE STEPS.** The 36" end-of-hall door returns to the E CMU end wall — now at the stepped-walkway level (≈−22½") — opening east onto the **four existing concrete steps**, which are drawn (±EST, 12" treads / 7" risers placeholder) in the always-visible as-built layer, plan, elevation and top view. W-side stacked doors unchanged. Sheet widened. Hallway-view labels decluttered to match the original elevation style. Measure the old steps (riser/tread/width, elevations, N–S position) — checklist §4. |
| 31 | 2026-08-09 | **ORIGINAL STAIR DIRECTION RESTORED — drop spread along the path.** No east-bound flight: in the door → 36⅜" landing → **2 incremental deep-tread steps (34") down the walkway east** → U-turn +2 winders → short flight down **west** (2 treads) → **+2 winders turning north** → land at basement level right at the existing bsmt door (42½" run-out, 91½" headroom). 9 risers @ ≈11¼" close the 101" drop exactly. Stove keeps the **41⅞" SW corner**, now **open to above** (ceiling = addition roof — Rev 30's low-ceiling limit gone); corner-SE flue unchanged. IRC 14-riser alternative leaves no stove corner without a longer dig (noted). Stepped walkway is legally a stair — guard/handrail + inspector sign-off flagged. |
| 30 | 2026-08-09 | **STOVE TO THE BASEMENT + FLIPPED STAIR.** Stove moved to the slab in the addition's SW corner (was main-level platform). Stair flipped to free the corner: main-floor door → **entry turn at the W end** (2 winder risers) → Q-flight **down heading east** (9 @ ≈11¼") → 41⅜" run-out → back west at basement level (≈91½" headroom) past the stove to the existing bsmt door. **Switchback retired** — the walkway strip is now plain main-level hall/storage. Stove under the entry landing (ceiling ≈61½" above stove top — confirm listed clearance); flue rises in the SW corner, **swivels out right above the old concrete S wall**, offsets to the **building's SE corner** and follows the building up — bracketed to the E-wall corner, topping ≈3' above the high roof edge (≈16'), 3-2-10 satisfied by riding the tall wall (supported, not free-standing; cold-draft flagged; exit height = old-wall top ±EST); combustion air below grade TBD; stove waits on the ≈41" remaining dig. Checklist §5 added. |
| 29 | 2026-08-09 | **SW WOOD STOVE (concept) + Q-WINDER STAIR.** Stove in the hallway addition's SW corner **at main level** on a 41⅜" platform decked over the west end of the stair strip — the same move that fixes the stair fit: 2 winder risers in the U-turn + a 7-riser straight flight (9 @ ≈11¼", Appendix Q) landing at the platform edge, with the basement passage running **under** the platform (≈91½" headroom) to the existing bsmt door. Addition interior re-anchored to the as-dug pit (146⅜"; end wall lands at the pit's E end). Hearth holds the walkway at exactly 36" clear. Class-A flue needs to top out ≈14'-4" (3-2-10 vs the 148½" E wall) — braced. Closet-above superseded. Also: old E concrete wall corrected to the pit's **east** side; end-of-hall door retired (doors stack on the **west**: planned main-floor door over the existing basement door); as-dug pit is now **non-toggleable** — the Hallway Addition layer just overlays it. All stove numbers pending a listed stove's clearance card. |
| 28 | 2026-08-09 | **STORY LAYERS + HALLWAY DETAIL.** Layer panel reduced to **six story toggles** — Main Floor (openings · div wall · plumbing · cabinets · patio) / Framing & Structure (studs · sheathing · subfloor · sill · rim · joists) / **Hallway Addition** (walkway floor + switchback, one layer) / **Basement As-Built** (CMU openings + the as-dug pit **with its measurements**, still visible when the hallway is toggled off) / Roof / Labels. Plan draws the as-dug pit (154"×86" red dashed + dims), the old areaway wall (26" off the E CMU, top ≈15" down) and the old 12" S wall. **Hallway Detail** section below the cabinet plan: the **real S-wall framing elevation** (rake 100½"→148½", studs @16" OC, slider R.O. + (2)2×12 header) extended **underground** — CMU story + slab at the real ≈101" drop, pit floor on the old 5'-0" foundation, ≈41" dig-remaining zone, walkway floor, concept Appendix-Q stair + the straight-run-doesn't-fit red flag — plus a zoomed **top view** of the hallway/pit cropped live from the plan. |
| 27 | 2026-08-09 | **AS-BUILT catch-up** from the 10-photo site batch (`images/PHOTO-LOG.md`) + same-day field numbers. W-wall window added (9" S of the W door **measured**; width assumed = N/bath window 34½") threaded through framing/sheathing/dims/materials/self-check. New **Bsmt CMU** layer: 32"×15½" basement windows (S at 24" off SE corner measured; N/W est.), E door tagged **basement level** as built (framed E wall above has no opening — main-level E-door R.O. + A↔door lap flag to be confirmed). N loft window flagged TO BE MEASURED. SE access **as-dug** recorded (pit 154"×86" · drop ≈101" rough · old 12" S wall · old E wall 26" off CMU · pit floor ≈41" above slab on the old 5' foundation) + new REAL-DROP stair-fit invariant — straight run doesn't fit as dug (winders / Q-stair / longer dig). Companion: `FIELD-MEASUREMENT-CHECKLIST.md`. |
| 26 | 2026-08-07 | Cabinet FRONT elevation rebuilt as a fully **generated, true-scale (4 px = 1")** drawing from CFG/`cabGeom()` — every box A–J, step level, bay width, box height, counter & loft plane dimensioned, plus a complete schedule card; real E-wall framing drawn behind (measured 148½" wall, E-door R.O. with king/jack studs, header, cripples, sole plate cut at the door, A ↔ R.O. lap flagged red). No hand-plotted geometry left in this view. |
| 01 | 2026-05-20 | Initial layout from voice transcript |
| 02 | 2026-05-20 | Window moved to N wall (40½" from E). S wall window placeholder. W wall solid. E=238¾", W=240¾" confirmed. |
| 07 | 2026-05-22 | Full parametric rebuild. Single source of truth. Datum corrected to exterior out-to-out. Rim/joist lengths recomputed. |
| 08 | 2026-05-22 | Wall framing layer added (2×6, 3-stud corners, 16" OC) |
| 09 | 2026-05-22 | Subfloor layer added (¾" T&G, staggered, cut sequence) |
| 10 | 2026-05-23 | Door · S (36" R.O.) added, 12" from west corner. South patio layer added. |
| 15 | 2026-05-24 | Door · W (36" R.O.) added on the west wall — left (N) edge on the wall centerline (84⅜" from S corner). Threaded through all layers + self-check. |
| 16 | 2026-05-24 | Wood Stove layer added — small (~24"×20") stove on the basement EAST wall, a few feet north of the E door, squared to the wall. Backing the high (E) side lets a straight-up Class-A flue exit near the ridge → only ~3 ft of pipe above the roof. Hearth pad + framed floor opening (lands in a joist bay, no joist cut) → upper level → roof (flashing + storm collar). South elevation shows the near-ridge flue to NFPA 211 3-2-10. Parametric CFG.stove (wall 'E'/'W') + self-check. Footprint only — confirm listed clearances. |
| 17 | 2026-05-25 | Laundry layer added — washer + dryer side-by-side on the basement WEST wall, up near the NORTH corner (north of the W door). Each ~27"×31"; ~55" run, 6" off the N wall. Drawn below the floor deck (dashed). Parametric CFG.laundry (wall 'W'/'E') + self-check (in interior clear, backs to wall, clears W door, no stove overlap). Footprint only — confirm hookups/drain/vent/clearances. |
| 18 | 2026-05-25 | West eave overhang increased 18" → 30". N/S eaves remain 18". Within IRC R802.4.5 1/3-span limit (~36" max for 9'-2" rafter span). Rafter tails 12" longer; fascia/soffit/gutter position moves out accordingly. No structural hardware changes required. |
| 19 | 2026-05-25 | Plan-view window framing added to the **N wall window** — king studs (outside the R.O.) + jack/trimmer studs (inside), with the N-wall field studs now interrupted through the opening, matching how the S/W doors are framed in plan. Header, rough sill & cripples already shown on the N elevation. Added self-check INVARIANT 4c (N window kings/jacks clear the corner posts). HTML rev labels bumped 17 → 19. |
| 21 | 2026-06-10 | South wall window (34¼" R.O.) replaced with a 72" (6') patio sliding door, centered (24½" each side). Header upgraded to (2) 2×12 + ½" OSB. |
| 23 | 2026-08-05 | SE basement access addition added (switchback off the E door: walkway east → U-turn → stairs down west), with overhead closet at the SW end. E door updated to 38" R.O. per measurements. Sheet widened. |
| 25 | 2026-08-06 | **SINGLE SHEET.** `foundation-blueprint.html` consolidated per field request: blueprint plan first → wall elevations → cabinet plan (elevations + plan + cut lists merged in from `stair-cabinet-plan.html`) → collapsed Notes & Reference. Cabinet-stairs now drawn **dashed into all four wall elevations** (stair run on E/W, kitchenette + stair profile on N/S, loft band everywhere; the A ↔ E-door clash drawn red on the E elevation). Detail lists moved out of view: per-wall materials lists + the cabinet box breakdown/door schedule are saved in collapsed sections. Nav is in-page anchors. Sidebar retired as a column. |
| 24 | 2026-08-05 | **PHASE 2 · CABINETRY.** Cabinet-stair combo integrated from the Cabinets project (new Cab Stairs layer + `stair-cabinet-plan.html` page): storage stair vs the E wall climbing N to the loft (90" rise, 7 equal risers), kitchenette folded in (straight 22" counter, recessed dividing wall, boxes A–I). Old L-kitchenette superseded. Removed: anchor bolts (layer/invariants), construction checklist, cost estimate, rafter detail. Roof layer = reference only, off by default. Two deliberate fit-clash flags (120" vs 106" interior discrepancy): stair box A vs E-door R.O. (≈3⅛"), recess jog vs bath-door R.O. (≈3¼"). |
| 20 | 2026-05-25 | Plan-view framing added to the **E wall door** (basement door) — previously the E door showed on the East elevation and in the Openings layer but the Wall Framing layer ran field studs straight through it (no king/jack studs, no plate break), so the door "disappeared" in plan. Now framed exactly like the S/W doors: king studs (outside R.O.) + jack/trimmer studs (inside), E-wall field studs interrupted through the opening, and the bottom plate split at the door. Added self-check INVARIANT 4d (E door fits + kings/jacks clear the corner posts). HTML rev labels bumped 19 → 20. |

---

*Field verify all dimensions before framing.*
