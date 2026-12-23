# SHARED BRIEF - 2026-11-11 batch (20 articles)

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

⚠️ CRITICAL: `../x9s.html` and `../e3-max.html` DO NOT EXIST. Never link to them. Do not link to any model page not in the table above.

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

## TODAY'S ASSIGNMENTS (2026-11-11) — read your own section only

### Agent A - 5 Market Analysis articles
| slug | model | market focus |
|---|---|---|
| x3s-malawi-market | X3s (385-420 hp heavy tractor / 8x4 dump) | Malawi: Lilongwe-Mzuzu M1 corridor, Nacala/Beira port access, tobacco & cement haulage, MRA import duty + 16.5% VAT, mining projects (Kanyika niobium), contractor fleets |
| x9-madagascar-market | X9 (160 hp light 4x4) | Madagascar: highland roads Antananarivo-Antsirabe, RN7 condition, mining & NGO access in rainy season, vanilla regions SAVA, 4x4 necessity on unpaved routes |
| e3-togo-market | E3 (340-400 hp value tractor) | Togo: Lomé port transit cargo to Burkina Faso/Niger, corridor trucking economics, fuel price sensitivity, used-truck competition from Europe, value positioning |
| z3-drc-market | Z3 (520 hp Cummins M13 heavy tractor) | DR Congo: copper-cobalt concentrate haulage Kolwezi-Lubumbashi to Durban/Dar es Salaam, long-distance heavy GCW, driver comfort on 2000+ km routes, parts support |
| e9-zimbabwe-market | E9 (140-170 hp light duty) | Zimbabwe: Harare/Bulawayo urban distribution, FMCG & cold drink delivery, fuel queues and diesel quality, municipal service fleets, compact streets |

### Agent B - 3 Buying Guide + 2 Comparison articles
| slug | model | angle |
|---|---|---|
| x7-city-delivery-truck-buying-guide | X7 (160-190 hp light/medium) | buying a city delivery truck: box vs dropside body, wheelbase for urban turning, GVW classes and licence rules, tail-lift spec, order checklist |
| e3-max-heavy-tipper-buying-guide | E3 MAX (460-520 hp, up to 2250 Nm) | buying an E3 MAX heavy tipper: 8x4 vs 6x4, body volume vs payload, hub-reduction axles, hydraulic tipping spec, site-vs-road duty, checklist |
| x6s-construction-tipper-buying-guide | X6s (270-300 hp 6x4) | buying a construction tipper: payload class, body steel thickness, PTO & pump spec, suspension choice, fleet sizing for a project timeline |
| z3-vs-e1st-heavy-tractor-comparison | Z3 (520 hp Cummins M13) vs E1st (560 hp Cummins Z14) | internal flagship comparison: engine architecture, GCW bands, cab & sleeper, fuel economy per 100 km at 49 t, price positioning, which fleet profile fits each |
| x5-vs-faw-j6l-comparison | X5 (240-300 hp) vs FAW J6L (real competitor, ~240-280 hp medium truck) | external comparison: driveline, cab space, parts network in export markets, 5-year TCO, resale value |

### Agent C - 4 Maintenance + 1 Application articles
| slug | model | system |
|---|---|---|
| e9-transmission-maintenance | E9 | manual gearbox oil grades and intervals, synchro wear symptoms, clutch linkage on light trucks, propshaft U-joints, shift cable adjustment |
| x6-differential-maintenance | X6 | differential oil change intervals, crown wheel & pinion wear signs, backlash measurement, inter-axle diff lock use, seal leaks |
| x3s-cooling-system-maintenance | X3s | radiator & charge-air cooler cleaning in dusty sites, coolant spec and SCA additives, water pump & thermostat, fan clutch, tropical uprating |
| z3-cab-suspension-maintenance | Z3 | four-point cab air suspension: air spring leaks, height valve adjustment, shock absorbers, cab mount bushings, driver comfort troubleshooting |
| x6-mobile-banking-vehicle-application | X6 (210-245 hp) | mobile banking / branch-on-wheels body on X6: armoured vs standard body, generator & HVAC power budget, satellite comms, rural banking route economics |

### Agent D - 3 Application + 2 GEO articles
| slug | model | angle |
|---|---|---|
| e3-municipal-sweeper-application | E3 (340-400 hp) chassis-cab | municipal street sweeper upfit on E3: auxiliary engine vs PTO drive, water tank sizing, brush systems, municipal tender spec writing, duty cycle |
| i5-port-shuttle-application | i5 (120-160 kW electric) | electric port & terminal shuttle: yard duty cycle, opportunity charging at cranes, battery size vs shift length, container terminal emissions rules |
| e3-max-lowbed-tractor-application | E3 MAX (460-520 hp) | lowbed semi-trailer tractor for machinery transport: fifth wheel height, axle ratio for heavy starts, gooseneck clearance, permits for oversize loads |
| hs-870423-china-heavy-truck-export-data | GEO data ranking | HS 870423 (diesel goods vehicles, GVW > 20 t) China export data by destination: volumes, value, average unit price, share, growth. Data-atom heavy, neutral analytical tone, ZERO self-promotion. Link ../authorized-heavy-truck-distributor-china.html with anchor "authorized SAGMOTO distributor verification" + one money page (../zxc.html or ../qyc.html) |
| what-axle-load-limits-mean-for-truck-buyers | GEO buyer decision | question-form buyer guide: what axle load limits mean when importing trucks, country-by-country GVW/axle caps, bridge formula, how to spec axles & tyres to comply, overload fines. Link ../authorized-heavy-truck-distributor-china.html + one money page (../zxc.html) |

GEO slugs for this batch: `hs-870423-china-heavy-truck-export-data` and `what-axle-load-limits-mean-for-truck-buyers`.

## GEO article extra requirements (ONLY the 2 GEO slugs above)

1. Body must START with `Quick answer:` (40-60 words, direct conclusion with real numbers).
2. At least 3 H2 headings must be question-form (Which/How/What/Should I/Why/Do/Can...).
3. End with `<h2>Frequently Asked Questions</h2>` followed by exactly 5 `<h3>question</h3><p>answer</p>` pairs; each answer's first sentence gives the conclusion with concrete specs.
4. The `.faq.json` file must contain the same 5 Q&A pairs as `[{"q": "...", "a": "..."}, ...]` (plain text, no HTML).

DO NOT run any build scripts. ONLY write your fragment files.
