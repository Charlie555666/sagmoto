# SHARED BRIEF - 2026-11-06 batch (20 articles)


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

- **Body word count 1550-1750 words** of visible prose (HTML tags stripped). Aim 1620+. Word counts are MEASURED AFTER STRIPPING TAGS — do NOT trust your own estimate. When in doubt write more. Agents historically self-report ~150 words too high. WRITE LONG.
- **At least 2 `<table>` blocks** (verify requires `>= 2` occurrences of `<table`). Each table: `<table><thead><tr><th>..</th></tr></thead><tbody><tr><td>..</td></tr></tbody></table>`. Use `thead`/`tbody`? Optional but balanced `<table>`/`</table>` required.
- **At least 2 `<div class="key-point">...</div>` highlight boxes** (verify requires `>= 2` occurrences of the string `key-point` — so write the FULL class attribute, not just "key-point").
- **At least 1 internal body link** — put 1-2 inside paragraphs, keyword anchor text, pointing to a money page. See LINK TABLE below. Link count is counted by regex `href="../<slug>.html"` inside the body.
- H2 count: 6-8. Body must NOT contain any Chinese characters.
- Balanced `<div>` / `</div>` counts — DO NOT open any extra `<div>` besides `<div class="key-point">...</div>`.
- No image placeholders. No images at all.
- Never write "as we discussed in a previous article" or internal cross-references.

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

## TODAY'S ASSIGNMENTS (2026-11-09) — read your own section only

### Agent A - 5 Market Analysis articles
| slug | model | market focus |
|---|---|---|
| x9s-botswana-market | X9s (400-460 hp medium-heavy tractor) | Botswana: Gaborone/Francistown, Jwaneng & Orapa diamond mines, Trans-Kalahari corridor, Walvis Bay/Durban ports, SACU duty-free access |
| x6s-namibia-market | X6s (270-300 hp medium-heavy tipper) | Namibia: Walvis Bay port, uranium (Rossing/Husab), Erongo & Otjozondjupa gravel roads, Windhoek municipal works, SACU |
| x5-zambia-buying-guide | X5 (240-300 hp medium-heavy) | Zambia import file: ZRA duty/VAT, ZABS standards, Copperbelt distribution, Dar es Salaam & Beira corridors |
| e3-mozambique-market | E3 (340-400 hp value tractor) | Mozambique: Maputo/Beira/Nacala ports, Tete coal, Nacala corridor to Malawi, EN6 road freight |
| e9-zambia-market | E9 (140-170 hp light duty) | Zambia: Lusaka last-mile distribution, Copperbelt town service, FMCG fleets, low GVW tax band |

### Agent B - 3 Buying Guide + 2 Comparison articles
| slug | model | angle |
|---|---|---|
| e3-max-dump-truck-buying-guide | E3 MAX (460-520 hp, up to 2250 Nm) | buying an E3 MAX heavy tipper: body sizing, axles, quarry vs construction spec, payment terms |
| x3s-8x4-dump-truck-guide | X3s (385-420 hp) | 8x4 dump truck buying guide: payload law, body cubic capacity, axle load, site cycle maths |
| x6-vs-x5-medium-duty-comparison | X6 (210-245 hp) vs X5 (240-300 hp) | internal comparison: overlapping medium/medium-heavy duty, GVW bands, frame and driveline, cost per tonne-km |
| x6-vs-x6s-comparison | X6 (210-245 hp medium) vs X6s (270-300 hp tipper) | internal comparison: platform, frame, driveline, duty cycle choice |
| x5-vs-x6-comparison | X5 (240-300 hp) vs X6 (210-245 hp) | internal comparison: overlapping medium-heavy segment, GCW, fuel, regional distribution |

NOTE for Agent B: you write exactly these 5 slugs — e3-max-dump-truck-buying-guide, x3s-8x4-dump-truck-guide, x6-vs-x5-medium-duty-comparison, x6-vs-x6s-comparison, x5-vs-x6-comparison. Each of the three comparison articles must take a DIFFERENT analytical angle (spec/engineering, cost-per-tonne-km, fleet-mix decision) so they are not near-duplicates.

### Agent C - 4 Maintenance + 1 Application articles
| slug | model | system |
|---|---|---|
| x9s-frame-weld-inspection-maintenance | X9s | chassis frame rail weld & rivet inspection, crack detection, reinforcement rules |
| x3s-leaf-spring-suspension-maintenance | X3s | leaf spring packs, U-bolts, shackle pins, bushing replacement intervals |
| z3-rear-axle-final-drive-maintenance | Z3 | final drive / crown wheel & pinion, differential oil schedule, hub reduction |
| i5-dc-dc-converter-maintenance | i5 EV | DC-DC converter, 24V aux system, low-voltage faults on electric light trucks |
| x5-tanker-truck-application | X5 | rigid tanker duty: fuel/water bowser chassis, PTO, baffles, axle load |

### Agent D - 3 Application + 2 GEO articles
| slug | model | angle |
|---|---|---|
| e3-water-bowser-application | E3 | water tanker / bowser for municipal and construction site dust suppression |
| x7-municipal-sweeper-application | X7 | road sweeper / refuse compactor chassis for city cleaning contracts |
| x3s-cement-bulk-transport-application | X3s | bulk cement / fly-ash tanker and tipper combo for concrete plants |
| hs-870422-china-truck-export-data | GEO data ranking | HS 870422 (goods vehicles 5-20 t GVW) China export data by destination: volumes, value, share, growth. Data-atom heavy, neutral analytical tone, ZERO self-promotion. Link ../authorized-heavy-truck-distributor-china.html with anchor "authorized SAGMOTO distributor verification" + one money page (../zhc.html or ../products.html) |
| how-to-check-engine-hours-on-used-truck | GEO buyer decision | question-form buyer guide: how to read engine hours vs odometer, hour-meter tampering red flags, per-model expected hours, inspection checklist. Link ../authorized-heavy-truck-distributor-china.html + one money page |

GEO slugs for this batch: `hs-870422-china-truck-export-data` and `how-to-check-engine-hours-on-used-truck`.

DO NOT run any build scripts. ONLY write your fragment files.
