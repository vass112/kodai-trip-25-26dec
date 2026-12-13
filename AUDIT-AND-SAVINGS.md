# Detailed Audit & Money-Saving Options — Kodaikanal Trip Map

**Live page:** https://vass112.github.io/kodai-trip-25-26dec/
**Base plan audited:** 861 km · 3 rental days (leave 24 Dec 21:00, return 26 Dec night) · Innova diesel @10 km/L, ₹102/L
**Base vehicle total:** rent+extra ₹7,110 + diesel ₹8,782 + toll/parking allowance ₹1,700 = **₹17,592**

Method: full code review of the page's four script blocks, Node+jsdom test harnesses (stubbed Leaflet, real Leaflet, mocked OSRM routing, simulated two-user sync), and real OSRM measurements of every leg and every single-place removal.

---

## Bugs found and fixed

| # | Bug | Fix |
|---|---|---|
| 1 | **Madurai removal didn't reroute** — Kodai→Tenkasi leg was hard-coded through Madurai city | Leg is now dynamic: with Madurai → via Madurai city + NH744; without → via Usilampatti bypass + NH744 (saves 30.5 km). Instant static-geometry swap on tap, then precise OSRM redraw. |
| 2 | **Duplicate/stale arrows** after re-routing — old arrows stayed on the old line and new arrows stacked on top | Arrows now live in their own per-leg groups and are fully cleared/rebuilt on every re-route. |
| 3 | **All-or-nothing route update** — one failed/slow routing request cancelled every leg's redraw | Each leg now redraws as soon as its own route returns; failures keep the previous line. |
| 4 | **Stats jumped** when routing answered (fallback estimate → OSRM total) | One money method only: instant deltas measured from real OSRM (below). OSRM now only redraws geometry/arrows — money never jumps. |
| 5 | **Guessed per-place km savings were wrong** | Measured: Green Valley −16 km, Pillar/Guna/Moir **0 km** (same road), Kookal −18 km, Poondi −20 km, Mannavanur/Sheep shared −12 km only once, Pepper Falls −23 km, Madurai bypass −31 km, Kilavarai +13 km. |
| 6 | **Berijam saving was stale (−101 km)** | Villages leg actually measures 112.5 km with the Sheep Farm waypoint → corrected to −113 km. |
| 7 | **Removing "Home" broke the night leg's origin** | Home is now a forced hub waypoint (like Kodai Lake), always routed from. |
| 8 | **Village-road button desync during Berijam mode** — tapping it could resurrect hidden village lines/arrows | Button state is now managed by the choice logic + a guard that blocks the toggle while Berijam is active. |
| 9 | **Home-leg arrows stayed red** when the line turned grey for the Tenkasi night stop | Home arrows are recoloured with the line (grey dashed = next-morning drive). |
| 10 | **Sync ordering used device clocks** — a phone with a fast clock could block everyone's updates | Ordering now uses the sync server's own timestamp from its responses. |
| 11 | **Route-update note overwrote the sync note** ("updated from another phone") | Sync note is preserved; route note no longer clobbers it. |
| 12 | **Dead code** (unused helper + routing list) | Removed. |
| 13 | **Renderer-failure fragility** (found earlier): a Leaflet line-draw error could kill buttons/stats | Canvas renderer, safe line/group wrappers, and stats update protected by try/catch. |

### Known limitations (honest list)
- Route redraws need internet for the routing service (1–3 s typical). If it fails, the built-in line + instant money estimate stay correct enough; the Madurai bypass swap is instant and offline.
- Removing a place **on the way** (Theni, Pillar Rocks, Guna, Moir, Poombarai, Silver Cascade) correctly saves **0 km** — the car passes there anyway, so the line looks unchanged. Only the stop time is saved.
- Pepper Falls pin is at Pallangi village; the falls are a forest walk/jeep ride beyond it.
- Sheep Farm coordinates are approximate (village estate) — routing via it can add an apparent ~11 km in OSRM vs the Mannavanur Lake point alone. Real driving distance is the same estate road; treat that 11 km as a routing artifact, not cash (see savings note 8).
- Shared-state store is a free public demo backend: anyone with the link can change choices (intended for the group), and if that store ever resets, choices fall back to device-saved state + the “Copy link with these choices” link.

### Validation after fixes
- Logic harness (35 checks): **all pass**
- Mock-routing harness: **all pass** — incl. Madurai removal dropping the Madurai waypoint and using Usilampatti, Berijam 861→748 km, Poombarai removal redraw
- Sync harness (two simulated users): **all pass**
- Real Leaflet test: Kilavarai tap ₹17,592 → ₹17,855-class update and Undo restore ✔
- Live site verified byte-identical (MD5) to the tested file

---

## Ways to reduce money — transportation only

Base: **861 km · ₹17,592** (rent+extra ₹7,110 · diesel ₹8,782 · toll/parking ₹1,700), return 26th night, 3 rental days.

| # | Option | Km change | Vehicle total after | **Saving** | What you give up / note |
|---|---|---:|---:|---:|---|
| 1 | **Remove Madurai stop** (Usilampatti bypass) | −31 km (830) | ₹16,966 | **₹626** | Meenakshi Temple evening visit. Route: Batlagundu → Usilampatti → Thirumangalam → Rajapalayam → Tenkasi. |
| 2 | **Stop at Tenkasi night** (return 27th morning, 4th rental day) | 861 km, 4 days | ₹17,092 | **₹500** | Nothing — also the safer plan. The extra day's 200 included km outweighs its ₹1,500 fee. |
| 3 | **Skip Pepper Falls** | −23 km (838) | ₹17,128 | **₹464** | The Pallangi jeep/trek (also avoids its separate jeep/guide charges — get a quote if kept). |
| 4 | **Skip Poondi village** | −20 km (841) | ₹17,188 | **₹404** | Poondi stop only; Mannavanur/Sheep Farm remain. |
| 5 | **Skip Kookal Lake branch** | −18 km (843) | ₹17,229 | **₹363** | Kookal detour; Poombarai→Mannavanur direct. |
| 6 | **Skip whole viewpoints loop** (Green Valley, Pillar, Guna, Moir) | −39 km (822) | ₹16,804 | **₹788** | Four viewpoints. (Skipping only Green Valley saves 16 km ≈ ₹323; Pillar/Guna/Moir are on the same road — removing them alone saves ₹0.) |
| 7 | **Berijam instead of villages** | −113 km (748) | ₹15,310* | **₹2,282*** | *Before Berijam local taxi + permit costs (separate, quote first). Only a net saving if that quote is under ~₹2,282. |
| 8 | **Drop the village loop entirely** | −113 km (748) | ₹15,310 | **₹2,282** | Poombarai, Kookal, Mannavanur, Sheep Farm, Poondi — the biggest single cut. |
| 9 | **Fill diesel in Tamil Nadu** (Theni, Batlagundu, Madurai, Rajapalayam) instead of Kerala | — | — | **~₹158** | TN diesel ₹101.12/L vs Kerala ~₹103.76/L — about ₹2.64/L on ~60 L bought in TN. |
| 10 | **Negotiate extra-km rate ₹10 → ₹9** for an 800+ km trip | — | — | **₹261** | 261 extra km × ₹1. Ask the owner; also confirm km are pooled across days, not per-day. |
| 11 | **Drive for 11 km/L instead of 10** (tyre pressure, steady 70–80 km/h, gentle AC, engine braking downhill) | — | — | **~₹798** | 86.1 L → 78.3 L. Not guaranteed, but realistic on highways. |
| 12 | **Rental-day counting** | — | — | **₹0 (already optimal)** | Counting by calendar days (3 days) is *cheaper* than 24-hour periods (2 days) at this distance: 3-day rent+extra ₹7,110 vs 2-day ₹7,610. Keep calendar counting. |

### Best combinations

- **Least loss, recommended:** 🚩 Halt at Tenkasi (#2) + Madurai bypass if the temple visit is droppable (#1) → **830 km, ₹16,466 — saves ₹1,126**, and the return becomes a safe morning drive.
  Temple must stay? Then just #2 → **₹17,092, saves ₹500**, zero experience lost.
- **Keep everything you added (Pepper Falls + Poondi), save anyway:** #2 + #9 + #10 → about **₹16,673**, saving ~₹919 with no place removed.
- **Aggressive:** drop villages (#8) + viewpoints (#6) + Pepper (#3) → 686 km, **₹14,057, saves ₹3,535** — but the Kodai trip becomes essentially town + Madurai/Tenkasi only.

All figures are vehicle money only (rent, extra km, diesel, toll/parking allowance). Local taxi/jeep charges for Berijam/Pepper Falls are separate and must be quoted locally before counting them as savings.
