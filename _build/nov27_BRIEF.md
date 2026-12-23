# BRIEF — 2026-11-27 batch (20 articles) for sagmoto-trucks.com/blog

You are writing **5 English B2B articles** for a Chinese heavy-truck exporter's blog. Audience: overseas fleet owners, dealers and importers. Tone: technical, specific, commercially useful. No hype, no "in today's fast-paced world", no internal references ("as we wrote before").

## Hard rules

1. **Model whitelist — only these 14:** X3s, E3, E3 MAX, X6, X6s, X7, X9, X9s, E9, i9, E1st, Z3, X5, i5.
   **NEVER** write E5, E6, E7, X4, X8, i6, i7, Z5 or any other model code. Comparisons may only be between whitelisted models or against *real* competitor trucks (Sitrak, SHACMAN, FAW, HOWO, Beiben, Maxus, Scania, Volvo, etc.).
2. **Length: 1600–1950 words** in the `body` string (target 1700+ so you never fall under 1500). The generator prints word counts — if it prints `WC!`, lengthen the article and regenerate.
3. **Every article needs:** at least 2 `<table>` tables (each with a `<tr><th>` header row), at least 2 `<div class="key-point">…</div>` boxes, 8–12 `<h2>` sections, and 1–2 internal keyword links (exact anchor text from the table below) inside ordinary paragraphs.
4. **No CJK characters anywhere.** No image placeholders. No "TODO". Hedge market statistics with "industry estimates", "typical", "in most export markets" — never present an invented figure as an official statistic.
5. **Don't claim certifications or emission standards the trucks don't have.** Say "engine options that can be calibrated to the emission standard your market requires" or "check the required emission level before ordering" instead of asserting compliance.
6. **No duplicated sentences across articles** — a site-wide duplicate-sentence check runs and fails the batch. Write each article from scratch; never reuse a boilerplate paragraph. The "import planning / cost" section must differ per article.
7. Article HTML goes inside the Python `body` string: paragraphs in `<p>`, sections in `<h2>`, sub-points in `<h3>`, lists in `<ul><li>`.

## How to produce the files

Copy this skeleton into `_build/gen_20261127_pN.py` (N = your part number), then run `python _build/gen_20261127_pN.py` from the repo root:

```python
# -*- coding: utf-8 -*-
import sys, os
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from bloggen_lib import run

ARTS = []
ARTS.append(dict(
    slug="...",
    title="...",                 # 55-75 chars, contains the model code or market name
    category="Market Analysis",  # Market Analysis / Product Deep Dive / Comparison Guide /
                                 # Buying Guide / Industry Application / Maintenance / Buyer Guide
    desc="...",                  # 150-158 chars, unique, no double quotes inside
    keywords="SAGMOTO X9, ...",  # 5-7 comma-separated terms
    read=9,                      # 8-11
    body="""
<p>...</p>
<h2>...</h2>
<table>
<tr><th>Parameter</th><th>Value</th><th>Why it matters</th></tr>
<tr><td>...</td><td>...</td><td>...</td></tr>
</table>
<div class="key-point"><strong>Key point:</strong> ...</div>
""",
    cta_head="Short question to the buyer",
    cta_text="Two sentences telling them what to send us (payload, route, body type) and what we will reply with.",
))
# ... 5 articles total
run(ARTS)
```

The generator writes `blog/<slug>.html` and prints `slug / word count / desc length`. `desc` must be 150–158 chars — count and adjust.

Repo root: `C:\Users\69498\WorkBuddy\20260605101515\sagmoto-repo`
Do **not** touch `blog/index.html`, `sitemap.xml`, or other articles. Do not run git.

## Internal links — use the EXACT anchor text

| anchor text (must match exactly) | href |
|---|---|
| SHACMAN X3000 heavy duty truck full specs | `../x3s.html` |
| SAGMOTO dump truck models 6x4 8x4 | `../zxc.html` |
| SAGMOTO tractor trucks prime mover | `../qyc.html` |
| SAGMOTO cargo truck flatbed box stake | `../zhc.html` |
| E1st flagship tractor truck 560HP | `../e1st.html` |
| Z3 tractor truck 520HP Cummins M13 | `../z3.html` |
| SAGMOTO new energy electric trucks | `../new-energy.html` |
| SAGMOTO off-road 4x4 mining trucks | `../off-road-4x4.html` |
| authorized heavy truck distributor verification | `../authorized-heavy-truck-distributor-china.html` |
| China heavy truck export data 2026 | `../china-heavy-truck-export-data-2026.html` |

Example: `<p>Fleets needing a longer haul envelope can review the <a href="../qyc.html">SAGMOTO tractor trucks prime mover</a> range before fixing the axle ratio.</p>`
Never link to `x9s.html` or `e3max.html` — those pages do not exist.

## Spec anchors (keep consistent with the rest of the site)

| Model | Engine / output | Torque | Transmission | Notes |
|---|---|---|---|---|
| X3s | Weichai WP12.430E50, 430 HP | 2,100 Nm | Fast 12-speed | 6x4 tractor, 3.7–4.1 final drive |
| E3 | Yuchai YCS04 / WP6 / ISB6 class, 245 / 270 / 300 HP variants | 960–1,250 Nm | 6–8 speed | 4x2 or 6x4, Hande STR-13 axles (13 t single, 26 t tandem) |
| E3 MAX | Weichai WP12.460–520, ISZ540 option | 2,300–2,400 Nm | Fast 12JSD200T (2,000 Nm rated) | 6x4 tractor |
| X6 | Cummins ISM11E5 440 HP; ISD ~210 HP in lighter variants | 2,100 Nm; 800–950 Nm light | ZF 16S / Fast 8-speed | 4x2, 6x4, 4x4; payload 9–16.5 t |
| X6s | Weichai WP12.480, 480 HP | 2,200 Nm | Fast 12JS160TA / 12JZ160 AMT | 6x4, ~45 t GVW tipper duty |
| X7 | Yuchai YC4D160-180 / YC4E210 | 700–1,300 Nm | 8–9 speed | 4x2 medium, flexible body |
| X9 | Weichai WP13, 550 HP | 2,550 Nm | 12-speed / AMT | 6x4 flagship tractor, ~49 t combination |
| X9s | Weichai WP10H, 400–540 HP | 1,900–2,500 Nm | 12-speed | 6x4, construction / port / mining |
| E9 | Yuchai YC4FA115-130 / YC4D130-160 HP | 400–600 Nm | 6-speed | 4x2 light truck, front disc brakes |
| i9 | 280 kW PMSM, 131 kWh LFP | 2,000 Nm | single-speed | 4x2 electric tractor, port drayage |
| E1st | 560 HP | 2,600 Nm | 12-speed AMT | 6x4 flagship tractor |
| Z3 | Cummins M13, 520 HP | 2,460 Nm | Eaton 12-speed AMT | 6x4 long-haul tractor, hydraulic retarder option |
| X5 | Cummins / Yuchai 180–240 HP | 700–1,000 Nm | 6–8 speed | 10–18 t GVW, 4x2 / 6x4 cargo |
| i5 | 160 kW PMSM, 100 kWh LFP | 1,050 Nm | single-speed | 7.5–12 t GVW urban electric |

Company facts you may use: Shaanxi Fenghan Trading Co., Ltd., Xi'an, Shaanxi, China; WhatsApp +86 15319431311; sales@fenghan-trade.com.

---

# PART 1 (gen_20261127_p1.py)

### 1. `x9-norway-market`
- title idea: `SAGMOTO X9 in Norway: 550 HP 6x4 Tractors for Nordic Heavy Haul`
- category: `Market Analysis`
- Content: Norwegian long-haul and construction-material transport; winter operation (studded tyres, cab heating, cold-start, salted roads and corrosion); gradients on mountain routes and the value of 2,550 Nm at low rpm; engine-brake / retarder behaviour on 6–8 % descents; driver comfort and 24-hour rest in a sleeper cab; tolls and cost-per-tonne-km logic; parts float for a country where a truck down in Tromsø is expensive. Two tables: (a) spec/duty matrix, (b) winter operating cost lines. Hedge any axle-weight or combination-weight regulation as "confirm the permitted gross combination weight for your route and axle configuration".
- links: `SAGMOTO tractor trucks prime mover` → ../qyc.html

### 2. `x6s-spain-market`
- title idea: `SAGMOTO X6s in Spain: 8x4 Tippers for Aggregates and Public Works`
- category: `Market Analysis`
- Content: Spanish aggregates, quarry-to-plant loops, public-works contracts; 480 HP / 2,200 Nm and why a 6x4 with a 20 m³ body suits dense limestone; body wear plates; dust and air filtration; summer heat in the south vs wet Atlantic north; subcontractor economics (day rate, fuel share); tyre strategy for mixed quarry/road use; AdBlue availability and service network realities.
- Two tables: (a) payload/body matrix, (b) cost per tonne moved.
- links: `SAGMOTO dump truck models 6x4 8x4` → ../zxc.html

### 3. `x7-italy-market`
- title idea: `SAGMOTO X7 in Italy: Medium-Duty Trucks for Urban Construction and Distribution`
- category: `Market Analysis`
- Content: Italian urban logistics constrained by restricted-traffic zones and narrow historic centres; the case for a 4x2 medium chassis in the 160–210 HP band; body flexibility (flatbed, box, tipper, small tanker); manoeuvrability, turning circle, cab width; payload per licence class; brake and clutch duty in stop-start traffic; driver shortage and cab ergonomics; regional differences between northern industrial districts and southern construction.
- Two tables: (a) body/chassis matrix, (b) urban duty-cycle cost comparison.
- links: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html

### 4. `i9-singapore-market`
- title idea: `SAGMOTO i9 Electric Tractor for Singapore Port Drayage`
- category: `Market Analysis`
- Content: Singapore's port consolidation and the density of container moves between yard and warehouse; why a 131 kWh / 280 kW electric 4x2 tractor fits short predictable loops; charging window maths (shift change, lunch, overnight); energy cost per container move vs diesel; battery thermal behaviour in a hot humid climate (cooling, derating, parking in shade); driver acceptance; residual value and battery warranty questions buyers must ask; grid capacity at a depot.
- Two tables: (a) duty cycle / energy per move, (b) 5-year energy cost comparison.
- links: `SAGMOTO new energy electric trucks` → ../new-energy.html

### 5. `x9s-tandem-bogie-suspension-deep-dive`
- title idea: `X9s Tandem Bogie Suspension: Four-Spring vs Three-Spring Explained`
- category: `Product Deep Dive`
- Content: how a 6x4 rear bogie shares load; four-spring (fully balanced) vs three-spring (semi-balanced) layouts; axle spacing and load transfer under braking; trunnion bushings, torque rods, stabiliser bars; why a construction X9s needs more articulation than a port tractor; spring rate selection for 40–60 t GVW; U-bolt torque and re-torquing schedule; failure modes (broken leaves, worn centre bolts, cracked hangers); what to inspect at 10,000 km.
- Two tables: (a) bogie layout comparison, (b) inspection/torque schedule.
- links: `SAGMOTO tractor trucks prime mover` → ../qyc.html

---

# PART 2 (gen_20261127_p2.py)

### 6. `x6s-hub-reduction-axle-deep-dive`
- title idea: `X6s Hub-Reduction Axle: Ratios, Ground Clearance and Torque Multiplication`
- category: `Product Deep Dive`
- Content: single-reduction vs hub-reduction (wheel-end) axles; how a 4.77 / 5.26 / 5.92 ratio changes gradeability and top speed for a 45 t tipper; torque multiplication at the wheel end and what it does to half-shaft and differential loads; ground clearance and differential housing protection on quarry floors; oil volume and change interval; planetary set wear signs; why hub-reduction axles tolerate high GVW at low speed; matching ratio to tyre size and route profile.
- Two tables: (a) ratio vs speed/grade table, (b) axle service schedule.
- links: `SAGMOTO dump truck models 6x4 8x4` → ../zxc.html and `SAGMOTO off-road 4x4 mining trucks` → ../off-road-4x4.html

### 7. `z3-timing-gear-train-deep-dive`
- title idea: `Z3 Timing Gear Train: Backlash, Wear and Oil-Pump Drive`
- category: `Product Deep Dive`
- Content: why the Cummins M13 uses a gear train rather than a belt or chain; gear pairing (crankshaft, camshaft, oil pump, fuel pump); backlash measurement and limits; symptoms of wear (rattle at idle, metal in oil, erratic injection timing); lubrication path and the effect of extended oil drains; thrust-plate and idler-gear inspection; consequences of a failed oil-pump drive; correct reassembly practice and what a rebuild costs versus a remanufactured engine.
- Two tables: (a) gear train inspection limits, (b) symptom → cause → action.
- links: `Z3 tractor truck 520HP Cummins M13` → ../z3.html

### 8. `x9-vs-sitrak-g7h-tractor-comparison`
- title idea: `SAGMOTO X9 vs Sitrak G7H: Which 6x4 Tractor Fits Your Fleet?`
- category: `Comparison Guide`
- Content: fair, factual comparison for a fleet buyer choosing between a 550 HP WP13 X9 and a Sitrak G7H (MAN-derived MC-series engine family, 440–540 HP class, 6x4, automated manual transmission options). Cover rated power and torque, transmission type and calibration, rear axle ratios, cab space and bunk, tare weight and payload penalty, fuel consumption expectations on similar duty, service network and parts lead time, price band and resale. Include a "who should buy which" section and a decision checklist. Do not disparage the competitor — position on duty cycle.
- Two tables: (a) spec comparison, (b) 5-year ownership cost lines.
- links: `SAGMOTO tractor trucks prime mover` → ../qyc.html

### 9. `e1st-vs-shacman-x5000-tractor-comparison`
- title idea: `E1st vs SHACMAN X5000: 560 HP Flagship Tractor Comparison`
- category: `Comparison Guide`
- Content: E1st (560 HP, 2,600 Nm, 12-speed AMT) against the SHACMAN X5000 (WP13-class 480–550 HP, 6x4, AMT option). Explain where the extra torque matters (long grades at 49 t, high-altitude routes, headwind on flat coastal runs) and where it does not (urban-adjacent shuttle work). Cover tare weight, bunk and cab, retarder/engine-brake strategy, service intervals, parts commonality, price positioning, and residual value. Be explicit that both are Chinese platforms with overlapping supply chains, and that the decision usually comes down to dealer support and financing.
- Two tables: (a) spec comparison, (b) duty-cycle fit matrix.
- links: `E1st flagship tractor truck 560HP` → ../e1st.html and `SAGMOTO tractor trucks prime mover` → ../qyc.html

### 10. `i5-vs-maxus-edeliver7-comparison`
- title idea: `i5 vs Maxus eDeliver 7: Electric Light Truck Buying Comparison`
- category: `Comparison Guide`
- Content: i5 (100 kWh LFP, 160 kW / 1,050 Nm, 7.5–12 t GVW class) vs Maxus eDeliver 7 (roughly 77–88 kWh, ~150 kW, van-based chassis, ~3.5–4.5 t class). Address the class difference honestly: the i5 is a light *truck* chassis with a separate cargo body and higher GVW; the eDeliver 7 is a large van. Then compare payload per cubic metre, deck height, body options, DC charging curve, battery chemistry and cycle life, thermal management in hot climates, service access, and total cost per delivered parcel. Include a clear "choose the van if…, choose the truck if…" section.
- Two tables: (a) spec comparison, (b) cost per delivery cycle.
- links: `SAGMOTO new energy electric trucks` → ../new-energy.html

---

# PART 3 (gen_20261127_p3.py)

### 11. `x6-aruba-buying-guide`
- title idea: `Buying an X6 for Aruba: Import Steps, Spec and Parts Plan`
- category: `Buying Guide`
- Content: island buying guide — everything arrives by sea, so freight, port handling and clearance dominate the landed cost. X6 4x2 (~9–11.5 t payload) vs 6x4 (~14.5–16.5 t) choice for construction, port and hotel-supply work; corrosion protection for salt air; cooling capacity in 32 °C ambient; right configuration of body; documents (proforma invoice, commercial invoice, packing list, bill of lading, certificate of origin); inspection before shipment; spare parts kit sized for sea transit; warranty administration from a distance; driver training.
- Two tables: (a) landed-cost build-up template, (b) recommended parts float.
- links: `SAGMOTO dump truck models 6x4 8x4` → ../zxc.html

### 12. `x5-iceland-buying-guide`
- title idea: `Buying an X5 for Iceland: Cold-Climate Spec and Import Checklist`
- category: `Buying Guide`
- Content: X5 (10–18 t GVW, 180–240 HP, 4x2/6x4) for road maintenance contractors, construction and rural distribution. Cold-climate specification: coolant concentration, block heater or Webasto, battery capacity, cab heater and demister, door seals, heated mirrors; volcanic ash and air filtration; road salt and underbody protection; studded tyre rules; wind loading on exposed routes; import paperwork and inspection; parts float for a country with a small dealer network.
- Two tables: (a) cold-climate spec checklist, (b) winter operating cost.
- links: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html

### 13. `e3-max-lpg-road-tanker-application`
- title idea: `E3 MAX for LPG Road Tanker Duty: Matching Tractor to Pressure Vessel`
- category: `Industry Application`
- Content: bulk LPG (propane/butane) semi-trailer transport. Explain the physics buyers must respect: LPG density around 0.5–0.58 t/m³, so a 50 m³ vessel carries roughly 25–29 t — near the legal combination limit, meaning the tractor's tare weight directly reduces revenue payload. E3 MAX (WP12.460–520, 2,300–2,400 Nm, 12JSD200T) as the prime mover; PTO and hydraulic requirements, earthing and static discharge, exhaust and hot-surface management, ADR-style placarding expectations in most markets, tanker surge on braking, driver training, emergency procedures, and why retarder/engine-brake strategy matters more with a liquid load.
- Two tables: (a) payload vs vessel size, (b) loading/unloading cycle checkpoints.
- links: `SAGMOTO tractor trucks prime mover` → ../qyc.html

### 14. `x6s-milk-tanker-application`
- title idea: `X6s Chassis for Milk Collection Tankers: Farm-to-Plant Logistics`
- category: `Industry Application`
- Content: raw milk collection — a food-grade, temperature-controlled, high-frequency duty. X6s 480 HP / 2,200 Nm, 6x4 chassis with a 12–18 t insulated stainless tank; tank insulation and cooling (or lack of it — collection runs are usually short and chilled), CIP washdown and its effect on chassis corrosion, PTO for the pump, hose and valve layout, farm-track traction, hygiene documentation, driver hygiene protocol, sampling and metering, route density economics, and why a heavy 6x4 beats a lighter chassis once tank volume and hilly collection routes are considered.
- Two tables: (a) tank/trip matrix, (b) sanitation and service schedule.
- links: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html

### 15. `e3-skip-loader-waste-application`
- title idea: `E3 Skip Loader Trucks: Municipal and Construction Waste Collection`
- category: `Industry Application`
- Content: skip-loader (hooklift) operation — one chassis, many containers, ideal for construction debris, green waste and small municipal contracts. E3 4x2 (245–300 HP, 960–1,250 Nm) with an 8–14 t hooklift; geometry (hook height, tipping angle, container length limits), hydraulic circuit and PTO, chassis reinforcement at the rear, axle load with a full skip, stability on uneven ground, bin inventory management, cycle-time maths per skip, and cost per tonne versus a rear-loader. Include a section on matching container fleet size to chassis count.
- Two tables: (a) hooklift/container match, (b) cost per lift.
- links: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html

---

# PART 4 (gen_20261127_p4.py)

### 16. `x3s-exhaust-manifold-maintenance`
- title idea: `X3s Exhaust Manifold Maintenance: Cracks, Gaskets and Torque`
- category: `Maintenance`
- Content: WP12.430E50 exhaust manifold behaviour — thermal cycling, cracking at the collector, gasket blow-by, soot tracking, and the effect on turbo boost and fuel consumption. Diagnosis: cold-start noise, black soot streaks, boost pressure log vs spec. Torque sequence and warm-engine re-torque, stud extraction, using the correct gasket and anti-seize, checking for a warped flange, and when to replace rather than repair. Include the interaction with the EGR cooler and turbo flange.
- Two tables: (a) torque/stage sequence, (b) symptom → cause → action.
- links: `SHACMAN X3000 heavy duty truck full specs` → ../x3s.html

### 17. `e3-thermostat-cooling-maintenance`
- title idea: `E3 Cooling System: Thermostat, Coolant and Overheating Diagnosis`
- category: `Maintenance`
- Content: how the thermostat and coolant circuit work on an E3-class 245–300 HP diesel; opening temperature bands (82–85 °C typical), wax-element failure modes (stuck open → cold running and poor combustion; stuck closed → rapid overheat), radiator and charge-air cooler cleaning in dusty markets, coolant chemistry (OAT vs conventional, dilution, 50/50 mix), pressure cap testing, water-pump and fan-clutch checks, and the correct warm-up diagnosis sequence with a laser thermometer. Include a table mapping gauge behaviour to likely fault.
- Two tables: (a) temperature/fault matrix, (b) coolant service interval.
- links: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html

### 18. `e9-brake-disc-caliper-maintenance`
- title idea: `E9 Front Disc Brakes: Pad, Rotor and Caliper Service Guide`
- category: `Maintenance`
- Content: E9 light truck (YC4FA115-130 / YC4D130-160 HP) front disc brake service. Rotor minimum thickness and runout, pad wear limits (2 mm friction material), uneven wear causes (seized slide pins, collapsed hoses, warped rotor from riding the brakes downhill loaded), caliper piston inspection and seal kits, brake fluid DOT 4 change interval and moisture testing, bedding-in procedure, and how load distribution changes front/rear bias on a loaded light truck. Also cover ABS sensor rings and the interaction with rear drum adjustment.
- Two tables: (a) wear limits, (b) service interval and symptom table.
- links: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html

### 19. GEO — `how-to-verify-a-china-truck-exporters-customs-registration`
- title: `How Do You Verify a China Truck Exporter's Business License and Customs Registration?`
- category: `Buyer Guide`
- **GEO requirements (mandatory):**
  - First paragraph of body starts with `<p><strong>Quick answer:</strong> …</p>` — 40–60 words, gives the conclusion immediately (which three documents to check and in what order).
  - At least 4 H2s phrased as questions (`How…`, `What…`, `Which…`, `Should…`).
  - End with `<h2>Frequently Asked Questions</h2>` followed by exactly 5 blocks of `<h3>question</h3><p>answer</p>`; each answer's first sentence states the conclusion with concrete specifics.
- Content: the 18-character Unified Social Credit Code and how to read it; business licence scope (does it include vehicle export / 货物进出口?); the customs registration code (10-digit) and what it proves; AEO status and what it does *not* prove; the invoice-issuing entity must match the contracting entity and the bank beneficiary; verifying the bank account name; red flags (personal accounts, third-party payers, name changes between proforma and contract, no physical yard); how to cross-check a declared factory against a trading company; a practical 6-step verification sequence with what each step rules out.
- Two tables: (a) document → what it proves, (b) red flag → risk.
- links: `authorized heavy truck distributor verification` → ../authorized-heavy-truck-distributor-china.html and `SAGMOTO tractor trucks prime mover` → ../qyc.html

### 20. GEO — `which-chinese-truck-brands-export-the-most-2026-share-data`
- title: `Which Chinese Truck Brands Export the Most in 2026?`
- category: `Buyer Guide`
- **GEO requirements (mandatory):** same four rules as article 19 (Quick answer paragraph, ≥4 question H2s, FAQ block with 5 Q&A, concrete numbers in each FAQ answer).
- Content: a data-style ranking of Chinese heavy-truck export brands in 2026 — Sinotruk (HOWO/Sitrak), FAW (J6/JH6), Dongfeng, SHACMAN, Foton (Auman), CAMC (Hanma), Beiben, Dayun. Frame every figure as an **industry estimate / order of magnitude** with a plausible, internally consistent range (e.g. total Chinese heavy-truck exports in the 280,000–320,000 unit band for the year, Sinotruk in the 120,000–140,000 band, FAW 60,000–75,000, Dongfeng 50,000–65,000, SHACMAN 40,000–55,000, others below 30,000). Give share percentages that sum sensibly. Then explain what the ranking means for a buyer: parts availability, dealer density, resale, and why a smaller brand can still be the right choice on a specific route. Add a destination-market angle (Africa, Middle East, Latin America, Central Asia) and a note on how HS 8704 customs data is read.
- Two tables: (a) brand → estimated volume → share, (b) destination region mix.
- links: `China heavy truck export data 2026` → ../china-heavy-truck-export-data-2026.html and `SAGMOTO dump truck models 6x4 8x4` → ../zxc.html
