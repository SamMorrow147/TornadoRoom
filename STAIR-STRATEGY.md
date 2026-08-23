# Stair Strategy — Hallway / Basement-Access Addition

> Working reference for the SE switchback stair. Live geometry is `BP.stairGeom()` in
> `foundation-blueprint.html` (self-check `BP.verify()`). Updated 2026-08-20 against Rev 65.
> Numbers here will drift the moment the sheet changes — re-run the self-check before trusting
> an old copy. See `measurements.md` → *SE Basement Access* and
> `FIELD-MEASUREMENT-CHECKLIST.md` §4/§7/§8/§11/§12.

## 1 · The 5 doors


Everything below has to work *for* these five openings — the stair/walkway is the thing that
connects them, not an end in itself.

| # | Door | Wall | Level (FF) | Width | Status | What it's for |
|---|---|---|---|---|---|---|
| 1 | **E-Door stack** — Main E Door (upper) / existing Bsmt Door (lower) | Addition's W wall (= original building's E wall) | 0" (main) over slab −101" (bsmt) | 38" | **Existing** | The trunk connection — house ↔ addition, both floors, stacked in one opening |
| 2 | **N-W Door** | N wall, west end | 0" (main floor) | 34" R.O. | Concept | Exterior door at main-floor height (46" above grade) — needs a landing + steps outside |
| 3 | **N-E Door** | N wall, east end | −22½" (walkway E end) | 34" R.O. | Concept | Exterior door at walkway level (23½" above grade) — needs a landing + steps outside |
| 4 | **S-E Door** | S wall, at the SE landing after the N→S flight | −46" (grade) | 34" R.O. | Concept | The one true walk-out — opens onto the future extension at grade, no steps needed |
| 5 | **End-of-Hall Door** | E CMU end wall | −22½" (walkway E end) | 36" | Concept (reinstated) | Opens onto the 4 existing concrete steps, which continue down to grade (−46") outside |

Doors 2–5 are all still concept / field-intent — none has a header, landing, guard, or retaining
detail designed yet (checklist §8). Door 1 is the only one actually built.

## 2 · The path, tread by tread (Rev 65)

One continuous switchback, 9 uniform risers @ ≈11¼" (Appendix Q, ≤12"), closing the full
101" drop from main floor to slab. Every door sits *on* this path. The east-end "U-turn" of
Revs 31–62 was two winders hiding the N–S run. Rev 63 made that two equal 20¾" treads filling
the 41½" strip — neither a stride nor a landing. **Rev 65 keeps two N→S risers** (so the S-E
door stays at −44⅞") but gives R3 a natural **10½" tread** matching R2/R5, and the leftover
**31" is the SE platform** you turn west on. The west-end pie-slice winders of Revs 31–63 are
gone too — after the SE platform the remaining drop is a **straight west run at a natural
10½" tread**, last riser onto the slab, then a level 90° turn north under the west landing
to the bsmt door.

Walked from the main E door:

| # | Leg | Heading | Risers | Tread | Elevation | Plan | Doors |
|---|---|---|---|---|---|---|---|
| ① | West landing | — | 0 | 92⅜" × 42½" | **0"** | Walkway, west of first nosing. This is the only 0" framed floor in the addition. | Main E + N-W |
| ② | Walkway | **W → E** | 2 | 10½" | 0" → **−22½"** | Two normal treads on the walkway | — |
| — | East landing | — | 0 | 42" × 42½" | **−22½"** | Walkway, east end | N-E + End-of-Hall |
| ③ | R3 | **N → S** | 1 | **10½"** (matches R2 / R5) | −22½" → **−33¾"** | First step off the east landing into the stair strip | — |
| — | SE platform (R4) | — | 1 | **31"** (rest of the 41½" strip) | **−44⅞"** | Against the old poured S wall. Plant, turn west. | S-E (grade −46", 1⅛" off) |
| ④ | E→W flight | **E → W** | 5 | 10½" (4 treads + last riser onto the slab) | −44⅞" → **−101"** | Stair strip, 42" of run. 113⅜" is available west of the SE landing; 4 × 10½" = 42" is what the treads need. | — |
| — | Slab landing | **→ N** | 0 | level 90° turn | **−101"** | Last nosing is 71⅜" off the building. Turn north into the hall, under the west landing. | — |
| — | Run-out | W | 0 | 42½" hall under the west landing | **−101"** | Walk west to the existing bsmt door | Bsmt E |

The 0" floor / header is the **west landing only** (7'-8⅜"), carrying the short N–S joists
onto a header at the walkway's south edge. There is no 12'-11" header spanning the whole well —
east of the first walkway nosing you have already gone down, and that volume is open stair.

Two doors share −22½" (N-E and End-of-Hall). S-E sits on the SE landing at −44⅞", 1⅛" off
grade. The existing bsmt door is the run-out.

## 3 · The oven/stove, and whether the steps work with it

Short answer: **yes — and Rev 64's straight west run is what finally gives it the room.**
The stove sits in the SW corner, off the *stair strip* (south side of the addition) at the
*bottom* of the run — a different band than the walkway steps (which are in the *hallway
strip*, north side, up at the top of the run). They don't share footprint.

- **Room available for the stove corner (E–W):** 71⅜" (`botTurnE − x0`, the last west nosing).
  The old winder square ate a 41½" block and left only 50⅞" — 3⅛" short of the 54" the
  stove+hearth wants. Killing the winders gives the corner 20½" back.
- **Room needed:** 54" = 12" back gap (flue riser clearance) + 24" stove depth + 18" front hearth
  clearance.
- **Spare: 17⅜"** — the listed-clearance card can still move the number, but the geometry no
  longer starts from a shortfall.
- **Stove fits N–S:** passes clean (20" width + 6" off the old S wall, well inside the 41½" open
  strip).
- **Flue routing:** passes clean — rear outlet → 6" west to a tee/cleanout → Class-A rises on
  brackets up the building's E CMU wall, the same wall the stove is backed onto. One open item:
  that riser is *inside* the addition's envelope at this point, so it needs a listed firestop +
  flashed boot through the walkway deck / addition roof (checklist §10).

## 4 · What's still unresolved, ranked by what to fix first

Pulled directly from `BP.verify().fail` plus the two structural PASS-with-caveat notes that flag
unsized work. Everything here is a **field/design decision**, not arithmetic the sheet can solve
on its own — that's why they're left failing rather than quietly resized.

1. **Frame the 0" landing and its header.** Rev 63: the 0" floor only exists over the west
   walkway landing (7'-8⅜" E–W × 42½" N–S). Joists run the short way onto a header at the
   landing's south edge — not a 12'-11" beam across the whole well. Header is still UNSIZED
   (species/grade/deflection), but it is a normal span, not an engineer-or-bust one. East of
   the first walkway nosing the volume is open stair (walkway steps + N→S + E→W onto slab).
2. **S-E Door vs. SE platform is a 1⅛" threshold**, not a 46" redesign. The door is at grade
   (−46"); the platform after R3 is −44⅞".
3. **Raised CMU wall vs. SE landing — 4⅜" lap.** Existing masonry at the pit's east end
   (≈272¼"–280¼", top ≈−30") sits inside the east-landing/N→S footprint and 14⅞" above where
   the SE landing wants to be. Two ways out: break that wall down to the landing, or re-lay
   the N→S flight around it. Blocked on confirming which side of the 23" bench is actually
   raised (checklist §4).
4. **New CMU end wall vs. the same raised wall — bearing detail needed.** Only 3⅝" of the 7⅝"
   end wall actually lands on the old block; the rest oversails the new L-footer. Needs a detail
   either bearing the end wall across both, or breaking the old block back — likely resolves
   alongside item 3.
5. **SE stove corner now has 17⅜" spare** — see §3. Rev 64's straight west run is what did it;
   the listed clearance card can still move the number.
6. **SE platform is 31" in the N→S direction of travel**, 5" short of IRC R311.7.6's 36".
   A 10½" tread plus a 36" landing will not fit in 41½". Stealing 5" from the east landing
   would put a nosing in the hall the N-E / end-of-hall walk uses. Inspector / Appendix Q.
7. **Housekeeping:** the self-check note for the E-end door still says the old concrete steps
   land at "≈−60"", left over from before Rev 33/38 corrected that to grade (−46"). The elevation
   drawing and the door-level math already use the correct number — just the one NOTE string is
   stale. Low priority, cosmetic.

## 5 · Secondary, lower-stakes items

- **N-W Door swings in** and its 32" leaf leaves only 10½" of the 42½" walkway clear while open —
  fine closed, worth a look if that's a real pinch point in use. Flip to swing out if so.
- All four concept doors (2–5) still need headers/lintels, exterior landings + guards + steps
  where they land above grade, retaining-wall design anywhere they cut below grade, frost depth,
  and flashing/threshold pans — none of that is designed yet (checklist §8).
- Old concrete steps (outside the end-of-hall door) are still ±EST: count/riser/tread/width and
  condition all need a tape measure (checklist §4/§7).
- Guard + graspable handrail along the stepped walkway's open south edge is called out but not
  drawn as a built detail yet — flag it for the inspector conversation either way, the whole
  walkway is legally a stair.

## 6 · Change log

| Date | Change |
|---|---|
| 2026-08-20 | Rev 65. N→S strip is no longer two 20¾" deep treads. R3 is a natural 10½" (matches R2/R5); R4 is the leftover 31" SE platform — the 90° turn west and the S-E door. Two N→S risers kept, so the S-E door stays at −44⅞". 31" is 5" short of IRC's 36" landing; a 10½"+36" pair will not fit in 41½". |
| 2026-08-20 | Rev 64. West-end pie-slice winders dropped. After the SE landing the remaining 5 risers are a straight E→W flight at a natural 10½" tread (4 treads = 42" of the 113⅜" available); last riser lands on the slab; level 90° turn north under the west landing to the bsmt door. Stove corner 50⅞" → 71⅜" (the 3⅛" shortfall is gone). |
| 2026-08-20 | Rev 63. East-end winder U-turn replaced with 2 straight N→S treads filling the 41½" stair strip (field: "about 2 straight steps"). Path is now five named legs: 2 DN W→E, 2 DN N→S, 3 DN E→W, U-turn +2W → N, run-out. `BP.stairGeom()` is the tread-by-tread source; the construction-planning section draws every riser. 0" floor/header is the west landing only (7'-8⅜"), not a 13' span across the well. |
| 2026-08-19 | Initial version. Walkway steps confirmed as 2 normal 10½" treads (Rev 51, was 34" deep-tread) and repositioned next to the east door as a side effect. Verified against the live self-check (94/101 passing, same 7 pre-existing fails, none newly introduced). Stove clearance zone confirmed unaffected by the tread change. Fixed one stale self-check string ("deep (34\") treads" → live tread value). |
