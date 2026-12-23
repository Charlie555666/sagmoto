# SHARED BRIEF - 2026-11-13 batch (20 articles)

Repo root: `C:\Users\69498\WorkBuddy\20260605101515\sagmoto-repo`
You write ONE file per article: `C:\Users\69498\WorkBuddy\20260605101515\sagmoto-repo\_build\_parts\<slug>.body.html`
For GEO articles ALSO write `<slug>.faq.json` (UTF-8 JSON array of {"q":..., "a":...}, exactly 5 items).

## File format (exact)

```
<!--META
title: <English title, no inner description>
desc: <150-160 characters, unique>
keywords: <comma separated, include SAGMOTO model name>
category: <one of: Market Analysis | Buying Guide | Comparison Guide | Maintenance | Industry Application | Buyer Decision>
read: <7|8|9>
cta_h: <short CTA heading — DIFFERENT wording per article>
cta_p: <one sentence, DIFFERENT wording per article>
-->
<p>...</p>
<h2>...</h2>
...
```

META rules:
- `desc` MUST be 150-160 characters (verify.py enforces 140-165). Count carefully.
- `keywords` must contain the SAGMOTO model name.
- No `:` inside desc or keywords values except the first one separating key/value.
- cta_h / cta_p MUST differ from other articles in this batch in wording.

## Body requirements (verify.py enforces ALL of these)

- **Body word count 1550-1750 words** of visible prose (HTML tags stripped). Aim 1650+. Word counts are MEASURED AFTER STRIPPING TAGS — do NOT trust your own estimate. Agents historically self-report ~150 words too high. WRITE LONG.
- **At least 2 `<table>` blocks** (verify requires `>= 2` occurrences of `<table`). Each table: `<table><thead><tr><th>..</th></tr></thead><tbody><tr><td>..</td></tr></tbody></table>`. Balanced `<table>`/`</table>` required.
- **At least 2 `<div class="key-point">...</div>` highlight boxes** (verify requires `>= 2` occurrences of the string `key-point` — write the FULL class attribute).
- **At least 1 internal body link** — put 1-2 inside paragraphs, keyword anchor text, pointing to a money page. See LINK TABLE below.
- H2 count: 6-8. Body must NOT contain any Chinese characters.
- Balanced `<div>` / `</div>` counts — DO NOT open any extra `<div>` besides `<div class="key-point">...</div>`.
- No image placeholders. No images at all.
- Never write "as we discussed in a previous article" or internal cross-references.
- Do not use "x2" / "x3" as a multiplication word (e.g. "rear x2") — it trips the banned-model grep. Write "two" instead.

## Internal link table (use ONLY these targets — ../<target>)

| Topic | Anchor text idea | Target |
|---|---|---|
| X3s | SHACMAN X3000 heavy duty truck full specs | `../x3s.html` |
| dump/tipper | SAGMOTO dump truck models 6x4 8x4 | `../zxc.html` |
| tractor | SAGMOTO tractor trucks prime mover | `../qyc.html` |
| cargo | SAGMOTO cargo truck flatbed box stake | `../zhc.html` |
| E1st | E1st flagship tractor truck 560HP | `../e1st.html` |
| Z3 | Z3 tractor truck 520HP Cummins M13 | `../z3.html` |
| i9/i5/EV | SAGMOTO new energy electric trucks | `../new-energy.html` |
| off-road 4x4 | SAGMOTO off-road 4x4 mining trucks | `../off-road-4x4.html` |
| general | browse the full SAGMOTO truck range | `../products.html` |

⚠️ CRITICAL: `../x9s.html` and `../e3-max.html` DO NOT EXIST. Never link to them. Do not link to any model page not in the table above. GEO articles additionally link `../authorized-heavy-truck-distributor-china.html` with anchor like "authorized SAGMOTO distributor verification".

Example anchor usage inside a paragraph:
`<p>Operators comparing axle configurations can review the <a href="../zxc.html">SAGMOTO dump truck models 6x4 8x4</a> line-up before choosing a wheelbase.</p>`

## 🚨 MODEL WHITELIST — HARD RED LINE

ONLY these 14 models may appear anywhere in your text:
**X3s / E3 / E3 MAX / X6 / X6s / X7 / X9 / X9s / E9 / i9 / E1st / Z3 / X5 / i5**

FORBIDDEN — these DO NOT EXIST and must never appear: **E5, E6, E7, E8, X4, X8, X1, X2, i6, i7, i8, Z5, Z1, Z2**. A grep will reject them. "X9" and "X9s" are TWO DIFFERENT models — be precise which one you mean.

## Real specification data (use these; stay consistent)

| Model | Segment | Typical power | Engine family | Notes |
|---|---|---|---|---|
| X3s | Heavy tractor / 8x4 dump | 385-420 hp | Cummins ISME 420 / Weichai WP10-WP12 | 12-speed / 12JSD / Fast gearbox, 13T axles |
| E3 | Tractor / mixed | 340-400 hp | Yuchai YC6MK | value-oriented long haul |
| E3 MAX | Heavy mixed duty | 460-520 hp | Weichai WP12, up to 2250 Nm | heavy tipper + freight |
| X6 | Medium duty | 210-245 hp | Cummins ISD | GCW 12-60T, dropside/AWD |
| X6s | Medium-heavy tipper | 270-300 hp | Cummins ISD / Weichai WP7 | 6x4 construction tipper |
| X7 | Light/medium | 160-190 hp | Yuchai YC4E / YC6J | light urban & municipal |
| X9 | Light duty 4x4 | 160 hp | Yuchai YC4E | 4.5-25T GCW, all-wheel drive |
| X9s | Medium-heavy tractor | 400-460 hp | Weichai WP10/WP12 | regional tractor & port work |
| E9 | Light duty | 140-170 hp | Yuchai YC4D / YC4E | last-mile, sweeper, recovery |
| i9 | Electric medium/heavy | 245-410 kW peak, 350-450 kWh | Permanent magnet e-motor | ~250-300 km range |
| E1st | Heavy flagship tractor | 560 hp | Cummins Z14 | GCW up to 100T, flagship |
| Z3 | Heavy tractor | 520 hp | Cummins M13 | GCW up to 100T |
| X5 | Medium-heavy | 240-300 hp | Weichai WP7 / Cummins | regional distribution |
| i5 | Electric light/medium | 120-160 kW, 100-140 kWh | Permanent magnet e-motor | urban delivery, ~200 km |

Common components: Fast / 12JSD / 10JSD transmissions, 13T single-reduction or hub-reduction rear axles, ABS+ESC, air suspension option on tractors, leaf suspension on tippers, dual-circuit air brakes, engine brake / retarder optional.

## Company facts (use consistently)

- Exporter: **Shaanxi Fenghan Trading Co., Ltd.**, Xi'an, Shaanxi, China
- Brand: **SAGMOTO** (Shaanxi Automobile Commercial Vehicle) — primary brand. SHACMAN may be mentioned only for legacy/parts context.
- Authorization certificates: **SQIDACN 28**, **SAG-2025-201**; Business licence **USCC 91610132MAB0X7XG1M**
- WhatsApp: **+86 15319431311** · Email: **sales@fenghan-trade.com**
- Site: https://sagmoto-trucks.com

## Style

- B2B professional English, aimed at overseas fleet buyers / import distributors.
- Avoid reusing the same opening paragraph structure across your articles in this batch (a dup-sentence check runs across all 20).

## TODAY'S ASSIGNMENTS (2026-11-13) — read your own section only

### Agent A - 5 Market Analysis articles
| slug | model | market focus |
|---|---|---|
| x6-jamaica-market | X6 (210-245 hp medium duty, Cummins ISD) | Jamaica: Kingston port container drayage, tourism corridor Montego Bay-Ocho Rios freight, bauxite haulage, hurricane-season fleet resilience, RHD availability context, used Japanese truck competition |
| x9s-guyana-market | X9s (400-460 hp regional tractor) | Guyana: oil-boom logistics Georgetown to Linden/Region 9, Lethem road unpaved sections, ExxonMobil offshore supply chain demand, Brazilian border trade, fuel and tyre cost realities |
| e3-papua-new-guinea-market | E3 (340-400 hp value tractor) | Papua New Guinea: Highlands Highway Lae-Mount Hagen freight, mining supply runs (Porgera, Ok Tedi context), steep grades and wet-season mud, engine brake value, parts availability planning |
| x5-honduras-market | X5 (240-300 hp regional distribution) | Honduras: San Pedro Sula-Puerto Cortés corridor, CA-5 highway to Tegucigalpa, coffee export haulage, maquila logistics, customs at El Amatillo, financing-sensitive SME fleets |
| z3-zimbabwe-market | Z3 (520 hp Cummins M13 heavy tractor) | Zimbabwe: North-South Corridor Beitbridge-Harare-Chirundu, cross-border reefer and general freight to Zambia/DRC, fuel supply volatility, 49t GCW compliance, driver comfort on 900 km legs |

### Agent B - 3 Buying Guide + 2 Comparison articles
| slug | model | angle |
|---|---|---|
| x9s-regional-tractor-buying-guide | X9s (400-460 hp) | buying a regional-haul tractor (300-800 km routes): day cab vs sleeper, axle ratio selection for mixed terrain, fuel tank sizing, warranty scope, order checklist |
| e1st-long-haul-tractor-buying-guide | E1st (560 hp Cummins Z14 flagship) | buying a long-haul flagship tractor: 560 hp justification, retarder spec, sleeper cab amenities, telematics, GCW up to 100T use cases, total cost per km model |
| x7-refrigerated-box-truck-buying-guide | X7 (160-190 hp light/medium) | buying a refrigerated box truck: reefer unit drive (direct vs electric standby), insulation K-value, box volume vs payload, multi-temperature options, F-class insulation spec, checklist |
| e3-max-vs-x9s-heavy-tractor-comparison | E3 MAX (460-520 hp, 2250 Nm) vs X9s (400-460 hp) | internal comparison: which heavy tractor for which duty — engine torque curves, GCW bands, cab spec, fuel economy at 40-49t, price ladder, fleet fit |
| x6-vs-isuzu-forward-comparison | X6 (210-245 hp Cummins ISD) vs Isuzu Forward/FTR (real competitor, ~210-240 hp medium truck) | external comparison: driveline durability, cab ergonomics, parts pricing in Africa/Middle East, 5-year TCO, body-builder friendliness |

### Agent C - 4 Maintenance + 1 Application articles
| slug | model | system |
|---|---|---|
| x9-transfer-case-maintenance | X9 (4x4) | transfer case oil grades and intervals, 4x4 engagement linkage, front axle hub locks, prop shaft angles after lifting, off-road post-trip inspection routine |
| e9-brake-chamber-maintenance | E9 | service brake chamber diaphragm replacement, spring brake (parking) chamber safety, pushrod stroke measurement, air dryer cartridge, slack adjuster stroke limits |
| x7-leaf-spring-maintenance | X7 | leaf spring inspection for cracks and sagging, U-bolt torque re-check schedule, bushings and shackles, overload damage signs, parabolic vs multi-leaf options |
| i9-brake-system-maintenance | i9 (electric) | electric truck friction brake service with regen blending, brake pad wear patterns vs diesel, air compressor on EVs, EPB calibration, corrosion from low usage |
| e3-max-fuel-tanker-application | E3 MAX (460-520 hp) | fuel tanker rigid/semi application: ADR-style safety spec, pump and metering options, compartment layout, chassis stability with high CG, earthing and vapor recovery, fleet contracts with fuel distributors |

### Agent D - 3 Application + 2 GEO articles
| slug | model | angle |
|---|---|---|
| x7-food-truck-application | X7 (160-190 hp) chassis-cab | mobile food truck / catering body on X7: power budget for kitchen equipment, fresh/grey water tanks, hygiene compliance, body weight vs payload, street-vending regulations in export cities |
| i5-campus-shuttle-application | i5 (120-160 kW electric) | electric campus/industrial-park shuttle: depot charging plan, route energy model, passenger body options (minibus-style), quiet-operation benefits for hospitals/universities, TCO vs diesel minibus |
| z3-container-chassis-application | Z3 (520 hp Cummins M13) | container terminal and intermodal skeletal trailer haulage: twist-lock trailer pairing, port gate cycles, 40ft vs two-20ft loads, fifth wheel spec, yard-to-rail shuttle duty |
| what-incoterms-mean-for-truck-buyers | GEO buyer decision | question-form guide: what EXW/FOB/CFR/CIF/DAP mean when importing whole trucks from China, who pays what at each stage, ro-ro vs container shipping cost split, insurance responsibility, which Incoterm suits first-time buyers. Link ../authorized-heavy-truck-distributor-china.html with anchor "authorized SAGMOTO distributor verification" + one money page (../qyc.html or ../zxc.html) |
| hs-870490-china-truck-export-data | GEO data ranking | HS 870490 ("other" goods vehicles, incl. special-purpose and non-diesel/petrol) China export data by destination: volumes, value, average unit price, share, growth. Data-atom heavy, neutral analytical tone, ZERO self-promotion. Link ../authorized-heavy-truck-distributor-china.html with anchor "authorized SAGMOTO distributor verification" + one money page (../new-energy.html or ../products.html) |

GEO slugs for this batch: `what-incoterms-mean-for-truck-buyers` and `hs-870490-china-truck-export-data`.

## GEO article extra requirements (ONLY the 2 GEO slugs above)

1. Body must START with `Quick answer:` (40-60 words, direct conclusion with real numbers).
2. At least 3 H2 headings must be question-form (Which/How/What/Should I/Why/Do/Can...).
3. End with `<h2>Frequently Asked Questions</h2>` followed by exactly 5 `<h3>question</h3><p>answer</p>` pairs; each answer's first sentence gives the conclusion with concrete specs.
4. The `.faq.json` file must contain the same 5 Q&A pairs as `[{"q": "...", "a": "..."}, ...]` (plain text, no HTML).

DO NOT run any build scripts. ONLY write your fragment files.
