# Field Measurement Checklist

> Everything below is a number the blueprint currently **estimates or lacks**. Grab these with a tape
> next time you're on site, jot them next to each item, and I'll thread them through the model and
> clear the red field-verify flags. Recorded 2026-08-09 from the photo batch; ✅ items came in by
> phone the same day and are already in Rev 27.

## 1 · West wall window (NEW)
- [x] ✅ Gap door R.O. → window R.O.: **9"** (window S of the door) — in Rev 27
- [ ] R.O. width (assumed = N/bath window 34½" — confirm)
- [ ] R.O. height
- [ ] Sill height above the bottom plate

## 2 · North loft window (NEW — placeholder only)
- [ ] R.O. width × height
- [ ] Distance from the **E exterior corner** to the near edge
- [ ] Sill height above the loft floor (or above the N-wall bottom plate — say which)

## 3 · Basement (CMU) windows
- [x] ✅ Opening size: **32" × 15½"** — in Rev 27
- [x] ✅ S window position: **24" from the SE corner** — in Rev 27. **Re-confirmed Rev 42** by cross-ratio solve on the as-built photo (2026-08-18): 23.2" ±4", so the taped 24" holds. **Tightened Rev 47** by a full least-squares solve of the same projective map: **23.4"**, at 0.036 px residual
- [x] ✅ S window head: **≈12" below the top of the CMU** (IMG_9944 / field 2026-08-18). Rev 34's 30½" below the slider was a misread. Rev 36
- [ ] ⚠ **Patio slider position — one tape wanted (Rev 42):** SE corner → slider **E jamb**. The photo shows that jamb standing **plumb with the E edge of this basement window**, so it's modeled at **24"** (was 20½", which was only *derived* from "centered on the 121" wall"). That leaves **17" of wall west of the slider** — confirm, since it changes the corner framing and the header bearing on the west side. **Rev 47:** a full least-squares solve of the photo's projective map, letting the window edge and the jamb float **independently**, puts them at **23.4"** and **23.1"** — only **0.30" apart** at 0.036 px residual. The plumb alignment is now a *result* of the solve rather than an assumption, so the 24" is solid; take the tape as a formality, not to settle a question
- [ ] N window: distance from a corner (drawn at ~44" off the E corner, est.)
- [ ] W window: distance from the S corner (drawn at ~14", est.)
- [ ] Confirm N + W openings are also 32" × 15½"
- [ ] Confirm whether the E wall has any basement window (none visible in photos)

## 4 · SE basement access
> 📎 See `STAIR-STRATEGY.md` for the full door schedule (all 5 openings this stair has to serve),
> the level-by-level path, the stove clearance check, and these open conflicts ranked by what to
> fix first — this section and §7/§8/§11/§12 below are the source data it's built from.
- [x] ✅ Floor-to-floor drop: **≈101" (ROUGH)** — re-tape precisely before cutting stringers
- [x] ✅ As-dug pit: **154" × 86"**; old S wall 12" concrete; old E wall 26" off the E CMU, top ≈15" down; pit floor on the old 5' foundation (≈41" above the tornado-room slab)
- [x] ✅ Poured L-footer: **171" (14'-3") E–W** from the E CMU to the outer corner (2026-08-13, IMG_9948–9949) — addition interior now 163⅜". Rev 34
- [x] ✅ SE corner stack (IMG_9945): **36" grade → top of CMU** · **46" grade → main floor** — grade = −46" AFF. Rev 35
- [x] ✅ **Pit bottom = the demolished structure's OLD CONCRETE FLOOR, ≈5'-0" below the adjacent grade** (field 2026-08-18) → ≈**−106" AFF**, at/just below the tornado-room slab (−101"). **The "≈41 more dig" was a datum error** — the old foundation's 5'-0" is depth *below grade*, not below the main floor. Rev 38
- [x] ✅ **Old steps fall ≈24" (3 standard CMU courses)** from the E-end door and land on the **TOP** of the old foundation (≈ grade), not on the pit floor (field 2026-08-18). Riser solves to ≈5⅞". Rev 38
- [ ] Confirm with a tape now that it matters for the pour: grade → old concrete floor at the pit's middle, and the old floor vs the basement-door threshold (IMG_9947 suggests they're close)
- [ ] How level/sound is that old concrete floor — does it get broken out, capped, or used as the sub-base for the new slab?
- [ ] Depth of the old foundation below its own top (drawn as 5'-0" ±EST) — where is its footing/base?
- [ ] Which face is the 26" measured to (inside/outside of the old E wall)? And is that wall staying?
- [x] ✅ **Old E wall datum RESOLVED (field 2026-08-18):** the 15" is measured **down from the top of the old foundation**, i.e. ≈**2 CMU courses** below it → top ≈**−61" AFF**, well down in the hole. Revs 27–40 subtracted it from the MAIN FLOOR and drew a 7'-7" column standing 31" proud of grade. Same datum trap that produced the phantom dig. Rev 41
- [x] ✅ **Raised CMU step-up at the pit's E end (field 2026-08-18; geometry revised Rev 44 — see the terrace item below):** the front face of the raised CMU is **23" east of the old E wall's east face**, across a soil bench, and it stands **2 CMU courses (16") above the top of the old foundation** → top ≈**−30" AFF**. **That top is the top of the old cement staircase.** Cross-checks against the 2026-08-13 call: −30" is 23½" below the end-of-hall door threshold (−22½") ≈ 3 CMU courses door → grade. Rev 41
- [x] ✅ **It's a TERRACE, not a pad (Rev 44).** Pit photos looking **EAST** settle the arrangement: the old E wall **retains unexcavated ground** (≈5 courses above the old concrete floor, top ≈−62"…−66", confirming Rev 41), **its top is the bench surface**, the **23" is the BENCH depth** (E face of the old E wall → front face of the raised CMU), and the **raised CMU wall sits east of the bench on a poured band**, topping −30". Revs 41–43 drew 23" of solid raised block on the wrong side of that dimension.
- [ ] ⚠ **CONFLICT — the raised wall vs the concept stair (decide before the pour):** it's existing masonry **inside the addition footprint** (x ≈272¼"–280¼") and its top (−30") is ≈**15" ABOVE** where the concept stair's U-turn landing wants to be (−44⅞"), lapping the landing by **8"**. Either **break that wall down to the landing** or **re-lay the U-turn**. Still a failing self-check, but now an 8" wall rather than 23" of masonry — and the bench west of it is **earth to dig or fill**.
- [ ] Does the terrace run the **full N–S width** of the pit, or only part of it? (Drawn full-width ±EST — if it's partial the U-turn may thread past it.)
- [ ] Tape the **bench depth** (23", now the key dimension) and the **raised wall's thickness** (8" ±EST) and **course count**
- [ ] The **poured concrete band** the raised wall stands on is visible in both pit photos and is **not yet modelled** — get its top elevation, thickness, and how far it projects
- [ ] Confirm the **bench surface elevation** against the old E wall top (they should be the same line, ≈−61"): one tape from grade down to the bench
- [ ] ⚠ **Old concrete steps profile is now suspect:** they're still drawn descending from the **door level (−22½")**, but the field puts the staircase **top at −30"**, 7½" lower. Re-tape the step count, riser and tread, and whether you step **down** out of the end-of-hall door onto the top of the staircase
- [ ] E basement door: confirm 38" R.O. as hung, and threshold height above slab
- [x] ✅ **Stair decision (Rev 31 — original direction kept):** drop spread along the path — 2 deep-tread steps down the walkway east + 2 winders in the U-turn + 2 treads down west + 2 winders turning **north** to land at the bsmt door (9 risers @ ≈11¼", Appendix Q)
- [ ] Verify winder walklines (both turns) + riser uniformity across the stepped path with the inspector
- [ ] Guard + graspable handrail detail along the stepped walkway's open S edge
- [ ] N–S length of the L-footer return (E-end leg) — only the long E–W run is taped

## 5 · SW basement wood stove (concept — Rev 30)
- [ ] Pick the stove → get its **listed clearance card** (the corner is 41⅞" wide and open to above — wall clearances/shields are the numbers that matter now)
- [ ] Hearth R-value requirement (slab is non-combustible — likely fine, confirm)
- [ ] Combustion air plan (below grade, tight space — outside-air kit?)
- [ ] **Height of the old 12" concrete S wall's top** — sets where the flue swivels out (drawn at ≈−24" from main floor, ±EST)
- [ ] Exterior stack at the **building's SE corner**: wall-bracket spacing up the E-wall corner + the ~3' unsupported top above the high roof edge; accept/mitigate cold-stack draft (insulated chase?)
- [ ] Confirm the S-face penetration detail right above the old concrete (framed band there? clearance sleeve per Class-A listing)
- [ ] Check the elbow/offset angles against the Class-A listing (most cap at 30°)

## 5 · Electrical (for a future service layer)
- [ ] Disconnect/meter can: distance from S corner along the W wall + height to center
- [ ] Where the underground conduit runs (heads toward…?)

## 7 · Old concrete steps at the E end (Rev 33 — corrected direction, drawn ±EST)
- [x] ✅ Direction/height reference: steps are at the **same height as the old foundation** — they DESCEND heading east from the E door down to the old-5'-foundation / pit-floor level (≈−60"), not up to grade (was drawn backwards in Rev 32; fixed 2026-08-11)
- [ ] Riser heights + tread depths of all 4 steps (drawn solved to ≈9⅜" risers / 12" treads placeholder, spanning door level to old-fdn level)
- [ ] Width, and N–S position relative to the walkway strip / end-wall door
- [ ] Confirm the bottom step actually lands flush on the old foundation / pit floor (not short of it or past it)
- [ ] Condition — reusable as-is, or cap/repair?

## 8 · Three new side-wall doors in the addition (Rev 40 — ALL CONCEPT)
Locked from the field 2026-08-18: **32" doors (34" R.O.)**, positioned **6" off the near
corner** of the 163⅜" wall run. Thresholds: **N-W @ main floor 0"** (patio-slider height),
**N-E @ −22½"** (the walkway's E end, same as the end-of-hall door), **S-E @ −46"** (grade
= top of the old foundation), opening into the eventual extension.
- [ ] R.O. **height** — drawn at 82" (6'-8" leaf) ±EST. Confirm, and confirm swing side + in/out for each (drawing shows N-W in, N-E out, S-E out; the out-swings are there to dodge the end-of-hall leaf and the U-turn winders)
- [ ] Exact distance off each corner — 6" is drawn; it only leaves a corner post, so confirm it's buildable or move the door east/west
- [ ] **N-W is ≈46" above exterior grade** and **N-E is ≈23½" above it** — design the exterior landing, steps and guard for each, or lower the openings
- [ ] Headers over all three; and a **lintel + retaining detail** wherever an opening cuts the wall below grade
- [ ] Frost depth / footing at the new openings, threshold pans + flashing
- [ ] S-E: confirm the eventual extension's floor really lands at grade (−46") so the threshold stays flush — it's only 1⅛" off the U-turn landing (−44⅞") as drawn
- [ ] N-W swings in and its 32" leaf leaves only **10½" of the 42½" walkway** clear while open — decide if that's acceptable or flip it to swing out
- [ ] Egress / light-well requirements: does any of these three count as the addition's required exit?

## 9 · Greenhouse brick, south of the original build (Rev 43)
- [x] ✅ **Height fixed by one tie (field 2026-08-19):** **4 CMU courses**, with the **2nd course from the bottom lining up with the top of the old foundation** (−46") → **base ≈−62", top ≈−30"**, 32" of masonry
- [x] ✅ **Cross-check:** that −30" top is the same line as the raised CMU step-up / top of the old cement staircase (Rev 41) — two separate field descriptions agreeing
- [ ] ⚠ **E–W extent — not measured.** Drawn across the full 121" S wall (±EST). How far does the brick actually run, and where does it start/stop relative to the SE corner?
- [ ] ⚠ **N–S depth — not measured.** The brick is therefore **only in the section-elevation, not in the plan**. Give me the projection south of the S wall and I'll add the footprint
- [ ] Does the brick sit **against** the S CMU wall or stand off it with a gap? (Drawn as if it's in front of the wall in the same plane.)
- [ ] Is it brick, or CMU block? Described as "brick" but counted in "layers of CMU" — say which, and the nominal course height if it isn't 8"
- [ ] It crosses the S basement window, lapping its **lower 7½"** as drawn — confirm on site, since that affects light/ventilation to the basement and whether that window stays usable
- [ ] ~~Is any of it staying in the final build, or does it come out with the greenhouse?~~ **ANSWERED by Rev 81: it stays — it's the new greenhouse's foundation.** The build questions moved to **§13**

## 10 · Wood stove + flue, SE corner of the original build (Rev 46)
Field direction set the arrangement: stove in the **very SE corner, backed onto the old build's east wall**, with the **pipe running up that east wall**. Everything below is a clearance number that has to come off a listing, not off this drawing.
- [ ] ⚠ **Get the appliance's listed clearances** — the whole corner tuck-in depends on them. Drawn at **12" back** (CMU, east) and **6" side** (old poured S wall). Both surfaces are masonry at this level, so the reduced non-combustible clearances should apply — confirm on the stove's card
- [ ] ⚠ **Bracket standoff:** riser centreline drawn **6" off the CMU face**, giving 3" of air behind the pipe. Confirm against the listed wall-support/bracket for the pipe you buy
- [ ] The riser + its 2" clearance currently clears the stove's back with only **1" spare**. If the real bracket sets the pipe further out, or the listing wants more than 2", **the stove moves east** — re-check before you set the hearth
- [ ] ⚠ **The riser is INSIDE the addition's envelope.** That CMU face is enclosed by the addition at the stove, so this "exterior" pipe still penetrates the **walkway deck / addition roof** — needs a listed firestop and a flashed boot. Confirm where it lands relative to framing
- [ ] ⚠ **Flue top height is provisional.** Drawn 3′ above the building's high eave, set by the **10′/2′ rule off the MAIN roof** since the pipe sits ~6" off that wall. The **addition roof height is still TBD** — re-solve the top once it's fixed
- [ ] Confirm the stove has a **rear** outlet (drawn 4" below the top). If it's top-vent only, the connector and tee change
- [ ] Hearth pad: drawn wrapping the body with the 18" front clearance thrown **east** (the way it now faces). Confirm the required **R-value** and the pad's extent under and around the stove
- [ ] **Combustion air** — the stove is below grade in a pit. This needs a real answer, not a note
- [ ] Cold-stack draft on a below-grade appliance with an exterior-ish riser: worth asking the inspector and the pipe manufacturer

## 11 · Addition length = 163" exterior (Rev 47) — three things to settle on site
The tape (163" building E face → addition E face, excluding the cement stairs) shortened the addition **8"** and broke two things that used to fit. These are field calls, so the blueprint is showing them as failing checks rather than picking for you.
- [ ] ⚠ **Is the 8" really footer projection?** The footer measured **171"**, the footprint **163"**. An 8" projection past the wall face is plausible for an L-footer, but confirm it isn't a **second wall position** or a step in the pour — it changes what the end wall bears on
- [ ] ⚠ **New CMU end wall laps the existing raised CMU wall by 3⅝"** (end wall 276⅝"–284¼" vs raised wall 272¼"–280¼"). Decide: **bear the new end wall ON the existing masonry**, or **break the existing wall back** to make room
- [ ] ⚠ **SE stove corner is now 3⅛" short** — 50⅞" available vs 54" wanted (12" back gap + 24" stove depth + 18" front hearth). Options, roughly in order of least pain: trim the **front hearth** toward its listed minimum (16" typical, gains 2"), tighten the **back gap** to 11" (gains 1", but that leaves the flue riser zero spare), pick a **shallower stove**, or **re-plan the stair's bottom turn** to give the corner more run. Needs the appliance's actual listed clearances before choosing
- [ ] Re-confirm the **old cement stairs** now start at the new east face (284¼", was 292¼") — they moved 8" west with the wall

## 12 · New N basement wall + S→N joists + the south window band (Rev 48 — ALL CONCEPT)
The pit has only ever been walled on the **south**. Intent: build the **north wall**, run **joists south → north**, and carry the **north and east walls up to the top of the old cement staircase (−30")** while **leaving the old poured S wall alone** — which turns the strip under the joists into an above-grade **window band** that daylights the basement. Nothing in this section is taped; it is all derived from numbers already on the sheet.
- [ ] ⚠ **Tape the pit's north edge.** Everything here hangs off the as-dug 86" N–S. The addition is **9" wider N–S than the excavation**, so the new wall's face lands 9" north of the hole and the footing trench has to be cut past it — confirm before pricing the dig
- [ ] ⚠ **What does the wall stand on?** Drawn as **9 CMU courses + a 4" poured pad** on the old concrete floor (the 76" rise is 9½ courses, so it can't be all block). The **old concrete floor is not a known footing** — thickness, condition and bearing all unknown. This needs a real footing decision, possibly an engineer, for a **76" retaining wall**
- [ ] ⚠ **Base steps 31" up onto the unexcavated bench** east of the old E wall, so the footing is stepped. Nothing there is dug or taped
- [ ] ⚠ **What carries the joists across the window band?** Drawn as a **2×6 knee wall** plated top and bottom on the old poured wall, giving a **14½" R.O.**. A **beam on piers** is the alternative and would give taller glass in shorter runs. Pick one, then size lights, headers and the sill/flashing detail
- [ ] **Clear height below is 77½"** — 2½" short of the 80" habitable line. One more course (8") clears it. Decide now whether that space is a **room** (then go up a course, and it needs conditioning/egress) or **crawl/storage** (then 77½" is fine)
- [ ] ⚠ **The concept stair has NOT been re-solved** for a floor at −20½". It still runs from main floor 0" the full 101" to the slab, with its walkway stepping down in mid-air over the new deck. Once this deck is the addition's floor the stair starts there — **80½" of fall, fewer risers** — and the U-turn stops fighting the raised CMU. Also: the deck needs a **stairwell opening** that nothing has sized or framed
- [ ] ⚠ **S-E door threshold (−46", "at grade") is now 25½" below the deck.** Either it becomes the way **out onto grade off a landing**, or its FF follows the deck to ≈−20½"
- [ ] **The deck lands within 2" of the −22½"** the walkway already steps down to. Confirm the intent: this deck **is** the addition's floor, and the walkway's stepped profile lands on it rather than floating over it
- [ ] **East end:** the new CMU end wall's 3⅝" lap on the existing raised CMU becomes **intended bearing** at this height — but only 3⅝" of the 7⅝" wall lands on it, the rest oversails onto the L-footer. Detail the bearing across both, or break the old block back (see §11)
- [ ] Damp-proofing, drainage and backfill on a new below-grade wall; and whether the space below gets vented or conditioned

**Flat roof over the addition (Rev 83 — roof now, deck later):**
- [ ] ⚠ **Span-check the roof joists for the SECOND life.** Drawn 2×8 @ 16" OC spanning N–S (~7'-8" clear) — fine as a roof, but the future **deck** means 40 psf live + snow + guard posts. Confirm species/grade or step up now; re-framing later costs the membrane
- [ ] **Taper direction confirmed on site:** sleepers 2" (N) → 0" (S), ≈¼"/ft draining SOUTH — gutter + drip at the S eave. Check nothing at the S eave (walkway roof line, N-W door head trim at 82"+trim vs joist underside 96") collides with the fascia/gutter
- [ ] **The building joint:** the building's E wall continues up past the roof (~148½" at that line) — counterflash the roof membrane up that face; decide siding/WRB tie-in before the membrane goes down
- [ ] **Deck phase placeholders (undesigned):** guard around the roof edge, how people get UP there, and the door/opening that serves it — none drawn yet

## 13 · Greenhouse walls + roof on the Rev 43 brick (Revs 81–82 — ALL CONCEPT)
Three framed walls (W/S/E) on the greenhouse brick, the building's S wall as the fourth side; lean-to falling N→S off a +96" ledger; corner doors at 0" for the deck pass-through; the stair down to the growing area **along the W wall** (Rev 82). The whole section hangs off ONE field tie (§9: brick course 2 = old-fdn top). Before any lumber:
- [ ] ⚠ **Walk the brick.** Does it run on the **W, S, and E** sides, or only against the building? Only the run in front of the S wall is field-described — if a run is missing, that side needs a frost-checked stem wall first
- [ ] ⚠ **Brick E–W extent** — drawn the full 121" S wall (same ask as §9, now load-bearing: the walls sill on it)
- [ ] ⚠ **Brick N–S depth** — drawn **10'-0" (CHOSEN)**. Tape the outside face of the far (S) run off the building's S face
- [ ] **Brick thickness + condition** — assumed 8" nominal; check coursing, mortar, and whether the top course holds the −30" line level enough to sill on all the way round
- [ ] **Building S face at ledger height** — what's between +83¼" (slider header top) and +100½" (W-corner plate)? Sheathing/siding state, stud positions for lags, anything in the way of a 2×8 ledger at +96"
- [ ] ⚠ **DECIDE THE FLUE (the red self-check).** The Rev 80 Class-A route rises in the 24" pier east of the slider, 6" off the S face — **inside the greenhouse**, in the deck corridor, its horizontal run crossing the NE door's R.O. **end-on at threshold height (0" AFF)**. Options with numbers on the sheet: 6'-0" NE leaf + wall thimbles (12¾" band vs 10" needed — fits with 2¾" spare), notch the E wall around the pier, or reroute the flue. The riser also needs a firestopped, flashed roof penetration at ≈+94"
- [ ] **Deck structure** — the corridor is a surface at 0" only. Posts, ledger, joists, and how it lands each side of the two doors are undesigned
- [ ] ~~**W-wall stair vs glazing** — decide whether those bays glaze anyway, get kick panels, or stay solid~~ **ANSWERED by Rev 84: they glaze — the walls are salvaged patio panels, which are TEMPERED safety glass, exactly what code wants beside a stair**
- [ ] **Snow load (updated Rev 89)** — 2×6 rafters @ 24" OC now run ~138" of slope including the 12" S overhang tail; span-check for local snow before buying (or drop to 16" OC / 2×8) · roof glazing is **16mm multiwall polycarbonate** — purlin spacing per the manufacturer's span chart, and confirm sheet widths against the 24" rafter module
- [ ] **Gutter at the overhang tail** — the 12" S overhang gets drip + gutter at the tail fascia; pick where the downspout lands (the growing beds would happily take it — or a rain barrel)
- [ ] ⚠ **Greenhouse vs the planned 10'×10' patio slab (Rev 91)** — the plan now shows both, and they claim nearly the same ground south of the S wall. Decide which yields: drop the patio, shrink it to the strip west of the greenhouse, or move it. (The greenhouse deck at 0" already does the patio's job of a place to stand outside the slider.)
- [ ] **Deck far ends (Rev 91)** — the deck runs W door → E door at 0"; both continuations past the greenhouse are drawn as CONCEPT arrows only. Decide where each end lands (steps to grade? tie to the addition? dead-end rail?) and the structure under the whole run
- [ ] **Door leaves** — drawn 32"×76" because a 6'-8" leaf's header lands dead flush with the rake; confirm 76" (or 72" if the flue crossing goes over the NE door head) before ordering. The leaves stay SITE-BUILT — a salvaged panel can't be cut down to a leaf

**Salvaged patio-door walls (Rev 84 — the layout hangs on the real panels):**
- [ ] ⚠ **MEASURE THE PILE.** The drawn layout assumes the standard 6'-0"×6'-8" slider leaf, **36"×80"** — real panels run **34–37¼" wide × 76–80" tall** and **tempered glass cannot be cut**, so every wall dimension re-solves from the true width. Need **7 panels + 2 spares** (S 3 · W 2 · E 2 — Rev 88: all three walls back on panels); tape width AND height of every candidate
- [ ] **Window salvage IN RESERVE (Rev 88 — S wall went back to panels).** Still worth a tape when convenient, since both swap-in solves stay live if the panel pile comes up short: the **3 × 32"×44"** two-row kneewall wall (4½" triple posts + 16" odd-sash strip) and the **4 × 2'-0"×5'-0"** row (posts 3"·4½"·3"·4½"·3", +36% glass, no strip). The **1'×1' is OUT**. Any sash that opens is a candidate for the W/E vent band regardless
- [ ] **Check each IGU**: fogged/failed seal = dead panel (it will never clear up in a greenhouse) · look for the tempering stamp in a corner · frame vs bare glass — bare IGUs need stop bead both sides, framed leaves can screw to the posts
- [ ] **Mixed sizes?** If the pile isn't uniform, put the odd panels on the S wall (3 bays absorb variation better than 2) and keep the W/E pairs matched — the door-king trick needs both side walls to solve the same
- [ ] **Weight**: ~90 lb per panel — two people, glass suction cups help; panels set on setting blocks in the bay, never hard on the sill
- [ ] **If a panel dies later**: bays are stop-beaded, not glued — confirm the stop detail lets a panel come out without touching its neighbors

## 14 · Old NE foundation + fireplace slab (Rev 92 — NEW, from field + tape photos)
An L of existing foundation NE of the building: 97" north off the NE corner (taped), then 14'-0" east with an old fireplace slab under the middle of that wall. It's in the plan as-built now; these tapes true it up:
- [ ] ⚠ **The E leg: 14'-0" or 14'-3"?** One tape photo reads ≈171" along a run — and 171" is also what the SE L-footer taped, so first confirm which wall that photo shows, then tape the E leg corner-to-end
- [ ] **Wall thickness + alignment** — drawn 8" ±EST with the E face flush to the building's E face; tape the thickness and check whether it really continues the E wall plane or stands off it
- [ ] **Fireplace slab** — drawn "standard 1900s" 5'-0"×3'-0", centered on the E leg, protruding equally both sides. Tape width, depth, position along the wall, and which side it projects toward (that tells you which side the old structure stood on)
- [ ] **Top elevation** — photos show it standing proud of grade; one tape from the building's main floor (or the CMU top) to this wall's top puts it on the sheet datum
- [ ] **Condition + intent** — sound enough to reuse (garden wall? raised-bed spine? future structure)? And does anything else of this structure survive (N or E return walls, floor)?

## 6 · Long-standing open items (from measurements.md, still outstanding)
- [ ] Diagonals of the foundation (square check — E wall reads 2" shorter than W)
- [ ] Wall wobble / level variation per wall (sill-plate shimming plan)
- [ ] NW / SE / SW corner heights (only NE ~40⅝" recorded)

---
*Text or photo the numbers back and I'll fold them into the blueprint and clear the flags.*
