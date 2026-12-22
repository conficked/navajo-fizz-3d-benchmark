# Evaluating End-to-End 3D Structural Modeling and Automated Lumber Takeoffs: A 4-Model Benchmark on Navajo Fizz Grand Central Market

> **Live Interactive 3D Switcher (Toggle Between Opus 5.6, Gemini 4 Neon, 6.3 Astra, and Grok 4.7 High):**  
> 👉 **[Open Interactive Benchmark Viewer](https://conficked.github.io/navajo-fizz-3d-benchmark/)**  
> Direct links: [Opus 5.6 (95/100)](https://conficked.github.io/navajo-fizz-3d-benchmark/#opus-5.6) · [Gemini 4 Neon (85/100)](https://conficked.github.io/navajo-fizz-3d-benchmark/#gemini-4-neon) · [6.3 Astra (77/100)](https://conficked.github.io/navajo-fizz-3d-benchmark/#6.3-astra) · [Grok 4.7 High (46/100)](https://conficked.github.io/navajo-fizz-3d-benchmark/#grok-4.7-high)

---

## Abstract

We evaluated four independently generated, single-file offline Three.js web applications (**Opus 5.6 [Medium]**, **Gemini 4 Neon [Medium]**, **6.3 Astra [Medium]**, and **Grok 4.7 [High]**) tasked with executing a complex, real-world heavy-timber construction specification from scratch: reconstructing the **Navajo Fizz Grand Central Market** - a 7-building, 420,000+ board-foot post-and-beam commercial complex with nine auxiliary exterior structures - and producing a reproducible, geometry-driven lumber takeoff directly from the rendered 3D scene. Notably, Opus 5.6, Gemini 4 Neon, and 6.3 Astra were all run at **Medium** reasoning effort, whereas Grok 4.7 was the only model run at **High** effort. Each submission was audited against the complete project brief and manufacturer/bidder reference drawings through static source-code analysis, live headless browser execution, quantitative takeoff verification, and multi-view visual inspection. Across a 100-point rubric spanning site fidelity, structural section accuracy, roof-intersection geometry, material/stock rules, viewer UX, and takeoff reporting, **Opus 5.6 (Medium) achieved 95/100 (A)**, **Gemini 4 Neon (Medium) achieved 85/100 (B)**, **6.3 Astra (Medium) achieved 77/100 (C+)**, and **Grok 4.7 (High) achieved 46/100 (F)**. The results highlight a sharp divide in AI-generated AEC engineering software: while all four models solved the headline vertical elevation math (`32'-11"` ridge, `12'-8"` outer wall, `9'-4"` porch post), major accuracy gaps emerged in site-plan photogrammetry, 3D member orientation, cruciform roof intersections, commercial stock splitting, and takeoff surface accounting.

---

## 1. Benchmark Task & Specification

The benchmark required acting as both a senior Three.js developer and a timber construction estimator to deliver an original, offline single-file HTML viewer and reproducible lumber takeoff from raw architectural/bidder PDFs and written scope overrides. Key requirements included:

- **Site & Buildings:** Six identical market halls (**A–F**), each with a `30' × 96'` central gable, two `16' × 96'` enclosed lean-to wings, and two `10' × 96'` open porches (`62'` enclosed width, `82' × 96'` post grid, 9 transverse bents @ `12'` OC); plus one **Main Entrance** (`198'` overall spine with two `84'` wings, 14 spine bents = 7/wing leaving a `12'` interface bay, and a perpendicular `30' × 84'` default crossing with 8 bents alongside a toggleable `60'` 6-bent comparison).
- **Nine Auxiliary Structures:** Two gabled links (`C2` `16'×24'`, `T1` `10'×24'`, 3 frames each), one flat open entry pergola (`P1` `20'×12'` with `4×8` slats @ `24"` OC, no solid roof, dynamically repositioning when crossing changes `84' ↔ 60'`), and six single-frame entry canopies (`E1, E2, E4, E5` at `12'×8'`; `E6, E7` at `12'×6'`).
- **Transverse Section & Framing:** `10/12` center pitch, `18'-0"` hammer-beam underside (`5'` inward projection), `20'-5"` rafter seat, `32'-11"` reference ridge, `1'-3 1/8"` main rake extension; continuous `4/12` lower roof plane (`18'-0"` inner → `12'-8"` exterior wall → `9'-4"` porch post) with `2'-5"` clerestory and `1'-9 13/32"` outer overhang, with no stepped roofs or stacked beams.
- **Materials, Stock Splitting & Takeoff Rules:** Resawn Douglas Fir #1 for solid timbers/purlins/plates/fascia, pressure-treated Resawn DF #1 for sills, Standard DF #1 for `2×6` horizontal girts (@ `16"` OC) and `1×10`/`1×4` board-and-batten siding (@ `10"` OC), `1/2"` Structural I CDX `4×8` roof deck, and `1/2"` CDX wall sheathing. Purlins are `4×6` at `48"` OC (enclosed) vs. `24"` OC (porches/auxiliaries), split at frames (`14'` end stock, `12'` center stock, `12'` valley returns). Waste is `3%` framing / `10%` plywood, siding, and fascia, rounded up to even pieces/sheets per list.
- **Interactive Viewer:** Offline single-file HTML, responsive desktop/mobile UI starting in a collapsed finished aerial view, camera presets, view modes (Finished, Exposed Timber, Structural X-Ray, Client Reference), independent layer and structure toggles, member picking with overlapping-layer cycling, 2-point snap/surface measurement in `ft-in` / decimal ft / metric, and CSV + print-ready takeoff exports.

---

## 2. Visual & Interactive Demos

All company branding and crests were removed from each model prior to capture so evaluation focuses strictly on geometric, estimating, and engineering fidelity.

### Interactive Demo 1: Four-Model Comparison Cycle
*Animated comparison cycling through Default Aerial, Orthographic Site Plan, Transverse Bent Section, and Exposed Roof Junction views across all four submissions:*

![Four-Model Comparison Cycle](./media/demo2_models_compare.gif)

### Interactive Demo 2: Top-Scoring Model (Opus 5.6) Feature Tour
*Full interactive walkthrough of Opus 5.6 demonstrating its fitted client-render opacity overlay, structural X-ray mode, exposed valley junction, isolated bent with live dimensions, dynamic `84' ↔ 60'` crossing toggle (with `P1` repositioning), and live 5-tab lumber takeoff:*

![Opus 5.6 Feature Tour](./media/demo1_opus56_tour.gif)

---

## 3. Scoring Rubric & Overall Results

Each model was loaded offline in headless Chromium (`1280×760`), verified for zero runtime/console errors, audited at the source-code level, and scored on a weighted 100-point rubric:

| Evaluation Category (Weight) | Opus 5.6 (Medium) | Gemini 4 Neon (Medium) | 6.3 Astra (Medium) | Grok 4.7 (High) |
|---|:---:|:---:|:---:|:---:|
| **1. Site Layout & Client-View Alignment (15%)** | **15 / 15** | 9 / 15 | 10 / 15 | 5 / 15 |
| **2. Section, Framing & Hardware Geometry (25%)** | **24 / 25** | 18 / 25 | 19 / 25 | 10 / 25 |
| **3. Main Entrance Crossing & Auxiliaries (15%)** | **15 / 15** | 13 / 15 | 12 / 15 | 6 / 15 |
| **4. Materials, Stock Splitting & Takeoff Math (20%)** | **19 / 20** | 17 / 20 | 16 / 20 | 8 / 20 |
| **5. Viewer UI, Inspection, Dimensions & Exports (20%)** | **19 / 20** | 18 / 20 | 15 / 20 | 13 / 20 |
| **6. Offline Packaging & Spec Compliance (5%)** | 3 / 5 | **5 / 5** | **5 / 5** | 4 / 5 |
| **TOTAL SCORE** | **95 / 100 (A)** | **85 / 100 (B)** | **77 / 100 (C+)** | **46 / 100 (F)** |

> [!NOTE]
> **Reasoning effort:** Opus 5.6, Gemini 4 Neon, and 6.3 Astra were all run at **Medium** effort; Grok 4.7 was the only model run at **High** effort.  
> **Header crest check:** In the original un-scrubbed deliverables, Opus 5.6 lost 2 points in Category 6 for omitting the required brand crest image in its header (even though CSS styling for it existed), and Grok 4.7 High lost 1 point for substituting a generic A-frame SVG icon, whereas Gemini 4 Neon and 6.3 Astra both embedded the crest cleanly.

---

## 4. Detailed Comparative Analysis

### 4.1 Site Layout & Client-View Photogrammetry

![Default Aerial View Comparison](./media/fig1_aerial_comparison.png)

![Orthographic Site Plan Alignment Comparison](./media/fig2_plan_comparison.png)

- **Opus 5.6 (15/15):** Accurately reconstructs the angled pentagonal site perimeter, diagonal parking bays, triangular central courtyard planters, front plaza pavers, and symmetric building rotations (`A: -60°`, `B: -45°`, `C: +45°`, `D: +60°`). Uniquely, Opus 5.6 solved and embedded calibrated camera matrices for both client perspective renders with an interactive opacity slider, allowing direct pixel-level geometry verification.
- **Gemini 4 Neon (9/15):** Places the complex inside a generic rectangular asphalt box (`540' × 440'`). Halls `A–D` are shifted heavily west (`A: x=-172`, `B: x=-164`, `C: x=-56`, `D: x=+54`), breaking symmetry with the reference views. Its `Client Ref 1/2` presets are approximate viewpoints without reference overlays.
- **6.3 Astra (10/15):** Uses a generic square parking perimeter over a checkerboard ground plane. Building placement is more symmetric than Gemini 4 Neon, but hall rotations (`-30° / -36° / +57° / +53°`) deviate noticeably from the reference renders.
- **Grok 4.7 High (5/15):** Arranges the six halls in a rigid `90°` U-shaped grid (`±90°` and `0°` yaw) on a sparse olive ground plane with three flat parking strips. Even worse, its Main Entrance wings are separated by an open `30'` gap and never intersect the crossing, gable end triangles lack siding, and its `Main entry` camera preset aims at empty courtyard grass.

---

### 4.2 Transverse Bent Section & Framing Accuracy

![Transverse Bent Section Comparison](./media/fig3_bent_comparison.png)

All four models computed the core vertical section elevations (`18'-0"` inner wall, `12'-8"` outer wall, `9'-4"` porch post, `20'-5"` rafter seat, `32'-11"` reference ridge). However, Figure 3 exposes dramatic structural differences in 3D implementation:

- **Opus 5.6 (24/25):** Isolates a single transverse bent (Bent 5 of Hall E) with live interactive dimension callouts, mitered/plumb cuts at post faces, `6'-11 9/32"` queen-strut spacing, `5'-9"` lean-to strut offset, `7 7/16"` hammer-post drop, `2"` seat-notched `8×10` lean-to rafters (aligning top-of-rafter with `8×8` porch rafters), steel T/I/R plates, and the horizontal steel tension rod.
- **Gemini 4 Neon (18/25):** Contains two significant structural omissions visible directly in Figure 3: (1) **Porch tie beams (`8×10` at `8'` clear) and porch knee braces (`6×8`) are completely missing**, and (2) the lean-to tie beam sits at `11'-11"` instead of `9'-0"` clear. Additionally, its `Bent Section` preset isolates all 9 bents of Hall E stacked together rather than a single isolated bent.
- **6.3 Astra (19/25):** Properly isolates a single bent with both lean-to and porch tie beams/braces present, but runs members centerline-to-centerline without plumb/miter cuts, omits steel T-plates and tension rods, and approximates strut offsets.
- **Grok 4.7 High (10/25):** Suffers from severe 3D geometry inversion bugs visible directly in Figure 3: (1) **Hammer beams, hammer posts, and hammer braces project OUTWARD (`15' → 20'`) instead of inward (`15' → 10'`)**, poking straight out above the `4/12` lean-to roofs into midair; (2) **collar braces poke outward through the `10/12` roof** on both slopes; (3) **`lean-to-tie` and `porch-tie` beams slope down at `4/12`** underneath the rafters instead of sitting horizontally at `9'-0"` clear; and (4) the `Bent` preset shows all 9 bents of Hall A with exterior siding still visible rather than isolating a single bent.

---

### 4.3 Main Entrance Crossing, Roof Junctions & Bearing Honesty

![Main Entrance Exposed Timber Roof Junction](./media/fig4_junction_comparison.png)

- **Opus 5.6 (15/15):** Models 14 spine bents (7 per wing) spanning six `12'` bays and leaving the exact `12'` interface bay honest. Rather than fabricating unapproved posts, it marks **39 unconfirmed bearings** (interface girders, valley feet, peak ridge splice, nave crossing posts) via a toggleable `Bearing flags` layer and per-member inspector notes.
- **Gemini 4 Neon (13/15):** Models 14 spine bents, 4 valley rafters, trimmed valley roofs/purlins, and tags uncertain auxiliary locations (`E5, E6, E7`) as `Unconfirmed`. However, its crossing side walls extend straight down to `y = 0` from `z = ±15'` to `±42'`, slicing through the sloping lean-to and porch roofs, and the core ridge purlin is omitted across the `±15'` intersection.
- **6.3 Astra (12/15):** Adds unrequested `Interface post` and `Transfer rafter` framing at `±15'` to close the interface bay, inflating Main Entrance lumber without distinguishing unconfirmed bearings in the UI.
- **Grok 4.7 High (6/15):** Credit where due - it explicitly notes the unresolved `12'` wing bearing and valley splices in its notes array. Structurally, however, its West and East wings leave a `30'` open gap between them while the crossing starts at `z = o[2] + 41'` and extends south into the courtyard without intersecting the spine, its wings and crossing omit collar ties/queen struts/knee braces/ties, and its `P1` pergola never moves when toggling `84' ↔ 60'` (`crossing === 84 ? 0 : 0`).

---

### 4.4 Quantitative Lumber Takeoff & Stock-Splitting Audit

Every model computes its bill of materials directly from its 3D scene data using the mandated `3%` framing / `10%` sheathing-siding-fascia waste factors and even-piece/even-sheet rounding. The top three models land within **~4.5%** on total site board footage, while Grok 4.7 High diverges sharply due to three compounding takeoff bugs:

| Takeoff Metric (84 ft Baseline) | Opus 5.6 | Gemini 4 Neon | 6.3 Astra | Grok 4.7 High |
|---|---:|---:|---:|---:|
| **Single Market Hall (Ordered BF)** | 51,694 BF | 50,167 BF | 52,775 BF | 47,219 BF |
| **Single Market Hall Roof / Wall CDX** | 338 / 200 sh | 342 / 190 sh | 342 / 190 sh | 486* / 168 sh (+138†) |
| **Main Entrance 84 ft (Ordered BF)** | 101,233 BF | 101,663 BF | 106,051 BF | 81,027 BF |
| **Main Entrance 60 ft (Ordered BF)** | 95,716 BF | 96,119 BF | 99,853 BF | 76,323 BF |
| **Combined Exterior (Ordered BF / Roof CDX)** | 9,415 BF / 60 sh | 12,965 BF / 68 sh | 11,819 BF / 52 sh | 12,405 BF / 58 sh |
| **Site Total 84 ft (Ordered BF)** | **420,811 BF** | **415,629 BF** | **434,522 BF** | **359,948 BF** (−14.5%) |
| **Site Total Roof / Wall Plywood (84 ft)** | **2,792 / 1,580 sh** | **2,834 / 1,534 sh** | **2,818 / 1,502 sh** | **3,948* / 1,410 sh** (+1,160†) |
| **Max Fascia / Rake Stock Ordered** | `16'` / `12'` (Split) | `22'` / `20'` (Unsplit) | `22'` / `20'` (Unsplit) | `14'` (Split) / `22'` (Unsplit) |

*\*Grok 4.7 High double-counts every gable roof's plywood area (`2 * gableSlope * gableLen` on each slope = 4×), inflating site roof CDX by +41%.*  
*†Grok 4.7 High's surface loop also converts `kind: 'siding'` surfaces into 1,160 bogus `1/2" 4×8` Structural I CDX sheets.*

Key drivers of the quantitative deltas:
1. **Gemini 4 Neon's lower Market Hall BF (`50,167` vs. `51,694`)** is directly explained by omitting 18 porch tie beams (`8×10`) and 36 porch knee braces (`6×8`) per hall.
2. **6.3 Astra's higher Main Entrance BF (`106,051`)** reflects its added `±15'` interface posts/transfer rafters and centerline-to-centerline cut lengths.
3. **Commercial stock-splitting defects:** Gemini 4 Neon and 6.3 Astra failed to split `1×12` gable rake fascia (`21.2'` → `22'` stock) and `2×6` gable rake plates (`19.5'` → `20'` stock); Grok 4.7 High split eave fascia (`12'/14'`) but left `2×6` rakes unsplit at `22'`. Only Opus 5.6 split every trim and rake run at realistic commercial lengths (`≤16'` fascia, `≤12'` rake framing).
4. **Grok 4.7 High's triple takeoff error:** In addition to double-counting gable roof CDX (`3,948` sheets) and turning siding into `1,160` bogus CDX sheets, it hardcoded every `30'`-span `8×10` primary tie beam to `stockFt: 16` (cutting primary-tie BF in half) and omitted secondary framing on Main Entrance wings and crossing, undercounting total site lumber by ~60,863 BF (`359,948` vs. `420,811` BF).

---

### 4.5 Viewer UX, Measurement & Reporting Deliverables

![In-Viewer Lumber Takeoff UI Comparison](./media/fig5_takeoff_comparison.png)

- **Takeoff & Print Deliverables:** **Gemini 4 Neon** stands out here - delivering a 5-tab modal with KPI cards, a single comprehensive multi-section CSV, a formatted 1-page-per-tab print PDF, and the optional **6-individual-hall print set**. **Opus 5.6** provides a clean 5-tab modal with CSV and `@media print` CSS (active tab). Both **6.3 Astra** and **Grok 4.7 High** lack any in-viewer takeoff UI, site rollup, assumptions tab, or print/PDF export (flat CSV download only).
- **3D Inspection & Filtering:** **Opus 5.6** is the only model with a live **3D viewport material filter** (isolating any size/finish/treatment directly in 3D), full hover + click inspection with an explicit `Next layer 1/N` button, and arbitrary member-corner snapping in its measurement tool. **Gemini 4 Neon** restricts its material filter to the takeoff table and lumps `Trees`, `Planters`, and `Vehicles` into one toggle. **6.3 Astra** and **Grok 4.7 High** keep `Trees`, `Planters`, and `Vehicles` separately toggleable and include 2-point measurement (`Grok 4.7 High` adds a handy `Check 96 ft` sanity button), but neither provides a material filter.

---

## 5. Conclusions & Engineering Takeaways

1. **Passing unit-level math checks does not guarantee valid 3D geometry:** Grok 4.7 High passed its own `geometryChecks()` assertion (`ridgeOk: true`, `wallOk: true`, `porchOk: true`) while simultaneously projecting hammer beams outward through the roofs, sloping tie beams at `4/12`, disconnecting the Main Entrance crossing, and double-counting gable roof plywood. Visual + spatial verification is non-negotiable.
2. **Photogrammetric verification pays off:** Embedding calibrated client-view cameras with an opacity overlay (Opus 5.6) caught site-angle and layout errors that generic rectangular/square site plans (Gemini 4 Neon, 6.3 Astra, Grok 4.7 High) missed.
3. **Flagging ambiguity beats silent invention:** On an under-constrained `12'` spine-to-crossing interface bay, explicitly flagging 39 unconfirmed bearings (Opus 5.6) is far safer for pre-engineering estimating than silently inventing transfer rafters (6.3 Astra), letting walls clip through roofs (Gemini 4 Neon), or disconnecting the crossing entirely (Grok 4.7 High).
4. **No single model was 100% flawless:** Opus 5.6 delivered the strongest 3D engineering model and viewer (95/100), while Gemini 4 Neon delivered the strongest print-ready takeoff reporting package (85/100). Combining Opus 5.6's geometric/photogrammetric rigor with Gemini 4 Neon's multi-page print/PDF export pipeline represents the ideal benchmark target.
