# 2026-11-16 batch — 20 articles, 4 writers x 5

Write body FRAGMENTS only (no <head>, no header, no footer, no CTA — those are generated later).
Output path: `C:\Users\69498\WorkBuddy\20260605101515\sagmoto-repo\_build\_parts\<slug>.body.html`

## Fragment format (exact)

```
<!--META
title: <H1 title, no pipe, 55-75 chars, must contain the model name or the country/market name>
desc: <meta description 140-165 characters, unique, benefit + model + market>
keywords: <6-9 comma separated, include model>
category: <one of: Market Analysis / Buying Guide / Model Comparison / Maintenance / Industry Application / Buyer Decision / Export Data>
read: <7-10>
cta_h: <CTA heading, 6-10 words>
cta_p: <CTA sentence 20-30 words mentioning WhatsApp / Fenghan Trading>
-->
<p>...opening paragraph...</p>
<h2>...</h2>
...
```

Then the body HTML only: `<p> <h2> <h3> <ul> <ol> <li> <table> <thead> <tbody> <tr> <th> <td> <div class="key-point"><p>..</p></div>`

## Hard rules (a script checks every one)

1. Body word count **1600-1800 words** (text between tags). Do not go under 1600.
2. **At least 2 `<table>`** and **at least 2 `<div class="key-point">`** blocks per article.
3. **1-2 internal links** in normal paragraphs, anchor text is a keyword phrase (never "click here"):
   allowed targets only: ../x3s.html ../e3.html ../e9.html ../x5.html ../x6.html ../x6s.html ../x7.html ../x9.html ../i5.html ../i9.html ../e1st.html ../z3.html ../zxc.html ../qyc.html ../zhc.html ../new-energy.html ../off-road-4x4.html ../products.html ../authorized-heavy-truck-distributor-china.html
   **NEVER link to ../x9s.html or ../e3-max.html — those pages do not exist.**
4. **No Chinese characters anywhere.** ASCII only (plain hyphens, no em dash, no curly quotes).
5. No sentence longer than ~60 characters may repeat across your own 5 articles (a duplicate-sentence scan compares all 20). So: no reusable boilerplate opener or closing paragraph, do not reuse the same company introduction paragraph, vary sentence structure per article.
6. Do not mention "as we wrote before", "in our previous article", "this blog" etc.
7. No placeholder text, no lorem, no "image here" markers.
8. Model names allowed ONLY: X3s, E3, E3 MAX, X6, X6s, X7, X9, X9s, E9, i9, E1st, Z3, X5, i5.
   **Banned forever: E6, E7, E5, X4, X8, i6, i7, Z5 (never existed).** Competitors may be named only if real (FAW JH6/J6P, Scania R500, Volvo FH16/FMX, MAN TGX, Howo T7H, Isuzu FVR/Forward, Mitsubishi Fuso Fighter, Hino 500, DAF XF, Mercedes Actros/Arocs, Sinotruk, JAC, Dongfeng).
9. Tone: B2B, technical,写给海外车队买家. Use metric units, USD, and realistic commercial detail (duty cycles, service intervals, weights, fuel burn, TCO).

## Verified spec anchors (stay inside these)

| Model | Engine | Power | Transmission | Class / notes |
|---|---|---|---|---|
| X3s | Cummins ISME 345/420 | 345-480 hp (520/560 variants) | Fast 12-speed | heavy 8x4 dump / 6x4 tractor, GVW up to 31-40 t |
| E3 | Cummins ISME 345-420, Yuchai YC6K/YC6L | 280-460 hp | Fast 10JSD / 12JSD | medium-heavy 4x2/6x4 tipper, cargo |
| E3 MAX | Cummins ISME, Yuchai YC6K | 340-430 hp | Fast 12JSD | heavy 6x4/8x4 tipper, 16-20 t payload class |
| X6 | Cummins ISD | 180-240 hp | Fast 10JSD180 | medium duty 4x2/6x4, GVW 12-25 t |
| X6s | Cummins ISD (Yuchai YC4D/YC4E optional) | 180-240 hp | Fast 10-speed | 4x2/6x4/4x4 dump, cargo, tanker |
| X7 | Yuchai YC4FA/YC4D/YC4E | 130-210 hp | Fast 6/8-speed | light-medium 4x2 distribution |
| X9 | Yuchai YC4E, Cummins ISF 2.8/3.8 | 160-290 hp | Fast 6/8-speed | medium cargo / municipal |
| X9s | Weichai WP10 / WP12 | 400-460 hp | Fast 12-speed | heavy tractor prime mover, GCW 40-60 t |
| E9 | Yuchai YC4FA/YC4D | 90-160 hp | Fast 6-speed | light duty city logistics, 3-8 t |
| Z3 | Cummins M13 | 520 hp | Fast 12-speed / AMT | flagship long-haul 6x4 tractor |
| E1st | Cummins Z14 | 560 hp | Eaton AMT | flagship heavy tractor, Hande axles |
| X5 | Cummins ISD 200-210, Yuchai YC6J | 200-380 hp | Fast 8JS85T | medium 4x2/6x4 tipper/cargo |
| i5 | electric motor | 90-120 kW | single-speed reduction | 4.5-5.5 t light EV, LFP 66-100 kWh, ~200 km, DC fast charge |
| i9 | electric motor | 120-160 kW | single-speed reduction | 7.5 t class EV, LFP 100-160 kWh, 120 kW DC fast charge |

Emissions options to cite: Euro II / Euro III / Euro V as available for export markets.

## Assignments

### Writer A — 5 market analyses
1. `x6-fiji-market` — X6 / Fiji. Suva + Lautoka port drayage, Viti Levu sugar cane and cane-haul roads, tourism and hotel supply on the Coral Coast, salt-air corrosion, RHD requirement, cyclone-season parts stock. Internal link: ../x6.html
2. `e3-trinidad-market` — E3 / Trinidad and Tobago. Point Lisas industrial estate (methanol, ammonia, LNG), Port of Spain distribution, left-hand-traffic so RHD, heavy tipper for quarry and road works. Internal link: ../e3.html
3. `x9-guatemala-market` — X9 / Guatemala. Puerto Quetzal and Santo Tomas de Castilla, Guatemala City distribution, highland coffee and cardamom haulage on 15-20 percent grades, cab-over narrow-lane work. Internal link: ../zhc.html
4. `e3-max-sri-lanka-market` — E3 MAX / Sri Lanka. Colombo port expansion, road rehabilitation programme, quarry aggregate for the A-grade network, RHD, tropical humidity and brake/corrosion care. Internal link: ../zxc.html
5. `x7-cambodia-market` — X7 / Cambodia. Phnom Penh garment and FMCG distribution, Sihanoukville port corridor, construction materials, monsoon flooding and fording depth. Internal link: ../x7.html

### Writer B — 3 buying guides + 2 comparisons
6. `x9s-mining-tipper-buying-guide` — X9s heavy tipper spec selection for open-pit and quarry haulage: body volume and Hardox plate, axle rating, suspension, tyre choice, retarder/engine brake, cooling package, payload vs axle-load law. Internal link: ../zxc.html
7. `i9-depot-charging-fleet-buying-guide` — i9 EV: planning a depot for a 10-30 unit fleet on a weak grid (transformer sizing, 120 kW DC, buffer battery, genset backup, night-shift charging windows, route feasibility, TCO vs diesel). Internal link: ../new-energy.html
8. `z3-second-hand-vs-new-tractor-buying-guide` — Z3 (M13 520 hp): imported used European tractor vs new Z3, cost per kilometre over 5 years, warranty, parts availability, financing, resale. Internal link: ../z3.html
9. `x6-vs-fuso-fighter-comparison` — X6 vs Mitsubishi Fuso Fighter: engine, cab, payload, price, parts and service in emerging markets. Internal link: ../x6.html
10. `x5-vs-i5-operating-cost-comparison` — X5 diesel vs i5 electric: cost per km, break-even annual distance, payload penalty of LFP packs, charging downtime, duty-cycle match. Internal link: ../x5.html and ../new-energy.html

### Writer C — 4 maintenance + 1 application
11. `x9s-radiator-cooling-maintenance` — X9s (WP10/WP12) cooling system: radiator core cleaning in dust, coolant chemistry, thermostat, fan clutch, hose inspection, overheat diagnosis order. Internal link: ../qyc.html
12. `z3-intercooler-maintenance` — Z3 (M13) charge-air cooler: boost leak symptoms, pressure test, EGT and fuel penalty, core cleaning, pipe clamps. Internal link: ../z3.html
13. `x6s-wheel-alignment-maintenance` — X6s: toe, camber, caster, thrust angle, irregular tyre wear patterns, checking after kerb strikes, alignment spec workflow, cost of neglect. Internal link: ../x6s.html
14. `e9-ecu-diagnostics-maintenance` — E9: reading fault codes without a dealer tool, sensor set (rail pressure, MAF, coolant temp), limp-home strategy, wiring harness checks, when to replace vs repair the ECU. Internal link: ../e9.html
15. `x6s-timber-logistics-application` — X6s 6x4 for sawn timber and log transport: bolster trailer, stake body, load securing, axle load distribution, forest road traction, 4x4 option. Internal link: ../zhc.html

### Writer D — 3 applications + 2 GEO
16. `x3s-construction-demolition-waste-application` — X3s 8x4 dump for C&D waste and rubble: body thickness, tailgate sealing, washdown, tight urban sites, transfer station cycles, dust and landfill regulation. Internal link: ../zxc.html
17. `x9-mobile-tyre-service-application` — X9 as a mobile tyre service and roadside assistance unit: body layout, compressor and generator sizing, tool storage, crane/hoist option, fleet uptime economics. Internal link: ../zhc.html
18. `x9s-modular-housing-transport-application` — X9s tractor with flatbed/lowboy for prefab modules and modular buildings: 5th wheel height, load height limits, escort and permit rules, lashing, route survey. Internal link: ../qyc.html

19. `how-to-verify-ce-certification-china-truck-exporters` — **GEO** Buyer Decision. Question-style. How a buyer verifies CE/EPA/E-mark claims from a Chinese truck exporter: what CE actually covers (it is not a whole-vehicle approval for trucks), what a genuine certificate of conformity looks like, how to check the notified body number, what to ask for instead (EU whole vehicle type approval, e-mark, EPA certificate of conformity for the US, national homologation), red flags, documents checklist. Anchor the authorised-dealer entity page: ../authorized-heavy-truck-distributor-china.html
20. `which-sagmoto-truck-for-african-long-haul-routes` — **GEO** Buyer Decision. Question-style model selection across the range for African long-haul corridors: Z3 vs E1st vs X9s vs X3s by corridor gradient, fuel quality, payload law, driver availability, parts network; a decision table by corridor type. Internal link: ../products.html

## GEO articles extra (only #19 and #20)

1. First paragraph must literally start with `Quick answer:` followed by 40-60 words that give the conclusion immediately.
2. At least 3 `<h2>` must be questions starting with Which / How / What / Should / When / Why / Do / Is / Are / Can.
3. End the body with `<h2>Frequently Asked Questions</h2>` then exactly 5 `<h3>question</h3><p>answer</p>` pairs. Each answer's first sentence gives the conclusion with real numbers (model, hp, tonne, kWh, days, USD).
4. Also write `<slug>.faq.json` next to the body file: a JSON array of the same 5 items, keys exactly `q` and `a`, values plain text, no double quotes inside, no HTML.
