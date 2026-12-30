# SAGMOTO 2号站 Blog 2026-12-29 批次（20篇）生成简报

## 0. 硬规则（每篇必须，违反=返工）

1. **结构模板**：复制 `C:/Users/69498/WorkBuddy/20260605101515/sagmoto-repo/blog/e1st-turkey-market.html` 的 head/style/header/CTA/footer/scripts 结构，只替换标题、meta、正文、CTA 文案、schema 日期。
2. **CSS 两行必须是**：
   `<link rel="stylesheet" href="../css/style.css">`
   `<link rel="stylesheet" href="../css/app-pages.css?v=20261223">`
   外加第一行 swiper CDN CSS（照抄模板）。
3. **Logo**：文章内 src/favicon 用相对路径 `../images/sagmoto-original/7c996f42-7545-43cf-b326-fff928aa4f57.png`；og:image 与 schema publisher.logo 用绝对 `https://sagmoto-trucks.com/images/sagmoto-original/7c996f42-7545-43cf-b326-fff928aa4f57.png`。**严禁 omo-oss / thefastimg 任何链接。**
4. **geo meta 三行必须紧跟 twitter:card 之后**：
   `<meta name="geo.region" content="CN"/>` / `<meta name="geo.placename" content="Xi'an, Shaanxi, China"/>` / `<meta name="geo.position" content="34.3416;108.9398"/>`
5. **desc（meta description 与 og:description 同文）148-158 字符**，唯一，含车型或市场名，英文。keywords 逗号分隔，含 SAGMOTO 车型名。
6. **Article JSON-LD**：照抄模板结构，headline/description 与 meta 一致，datePublished/dateModified = `2026-12-29`，mainEntityOfPage.id = `https://sagmoto-trucks.com/blog/<slug>.html`。
7. **canonical** = `https://sagmoto-trucks.com/blog/<slug>.html`；`<title>` = `<标题> | SAGMOTO Blog`。
8. **正文**：`<div class="article-body">` 内 **1500-2000 英文词**（不含模板头尾），B2B 专业语气，面向海外车队买家。**至少 1 个 `<table>`（含 thead/tbody）**、**至少 1 个 `<div class="key-point">...</div>`（必须 `</div>` 闭合，不能写成 `</p>`）**、多个 h2/h3、ul/ol。禁止占位符、禁止中文/CJK 字符、禁止"我们之前写过"类内部引用、禁止标注图片位置。
9. **每篇正文自然段落内嵌 1-2 条站内关键词内链**（见下方每篇指定），锚文本必须**精确等于**指定文本，href 必须**精确等于**指定路径。`../` 相对 blog/ 目录。
10. **CTA**：`<div class="article-cta">` 内 h3/p 按主题写，链接必须含 `https://wa.me/8615319431311`（可带 `?text=` 参数）。
11. **footer** 照抄模板（含 "🌐 Our Network: Fenghan Trade (SHACMAN/SAGMOTO) · EV Trucks — Dongfeng Electric" 两链接，颜色 #C89B3C），三个 script 照抄。
12. **型号红线**：只允许 X3s / E3 / E3 MAX / X6 / X6s / X7 / X9 / X9s / E9 / i9 / E1st / Z3 / X5 / i5 / H6000 共 15 款。**严禁 E6/E7/E5/X4/X8/i6/i7/Z5 等清单外型号**（标题、正文、对比表、文件名一律禁止）。竞品可用真实品牌（Scania、Volvo、FAW JH6、Howo、Kamaz、Hino、MAN、Isuzu、DAF、Yutong、Mercedes-Benz、Ford Trucks 等）。
13. **每篇段落开头句不得照搬同批次或近期批次的模板句**（历史多次因跨批重复句返工），用具体市场/部件/车型细节开头。
14. **生成后自查**：词数、desc 长度、geo 三行、内链精确、table、key-point、div 平衡、CJK、禁用型号、标题与 og:title 一致。

## 1. 车型数据参考（真实参数，允许据此展开，不得虚构清单外型号）

- **X3s**：SHACMAN X3000 平台重型，Cummins ISM11 11L 420HP / 约 2000Nm，FAST 12JSD200T 12 速手动，6x4 自卸/牵引，GVWR/GCW 依配置。
- **E1st**：旗舰 6x4 牵引，Cummins Z14 13L 560HP / 2650Nm，Eaton 12/13 速全 AMT，高顶平地板卧铺，压缩释放式发动机制动。
- **Z3**：Cummins M13 520HP 牵引，中高端长途定位。
- **X9 / X9s**：重型平台，大马力柴油 + AMT 选装，自卸/牵引/载货。
- **E9**：中重型载货/牵引，区域配送与干线兼顾。
- **X6 / X6s**：中型平台，6x4/4x2，工程与区域运输。
- **E3 / E3 MAX**：中轻卡平台，玉柴/康明斯四缸-六缸，城市与城际配送。
- **X5**：中卡，载货/专用车上装。
- **i5**：轻型纯电城市物流车。
- **i9**：新能源平台（底部换电牵引 6x4、8x4 电动自卸/搅拌/环卫），详细参数见 `C:/Users/69498/WorkBuddy/20260605101515/outputs/_pdf_NEV_1218.txt`。
- **H6000**：陕汽 6000 出口平台多功能复合车型。**写 H6000 前必读** `C:/Users/69498/WorkBuddy/20260605101515/outputs/_pdf_H6000_1218.txt`。核心：牵引 4x2/6x4 GCW 42-120t 含 6x6 全驱超强版；自卸 6x4 标载 25t/加强 50t/矿用 70t，8x4 标载 31t/加强 70t/超强 90t；载货 6x2/6x4/8x4 标载 18-31t；卖点怠速噪声 50.1dB、ECE R29 03 碰撞、制动响应缩短 60%、LED 远光 ≥60m、360 环视、卧铺 1010mm。

## 2. GEO 文章附加要求（仅 #19 #20）

1. 首段以 `<p><strong>Quick answer:</strong> ...` 开头，40-60 词直接给结论（答案前置）。
2. 正文 h2 至少 3 个用问句式（Which / How / What / Should I...）。
3. 文末 `Frequently Asked Questions` 块：5 条 Q&A（`<h3>`=问题，`<p>`=答案），**每条答案首句直给结论并带具体参数/数字**（型号、马力、吨位、份额、日期、编号等真实数据）。
4. head 里 Article schema 之外**再加一个 FAQPage JSON-LD**（`@type: FAQPage`, mainEntity=5 条 Question/acceptedAnswer，与可见 FAQ 一致），两个 schema 并存。
5. GEO 数据文（#20）去自荐化口吻，堆数据原子：出口量/金额/份额/增速；文末内链已有数据集群文。
6. GEO 授权文（#19）内链 `../authorized-heavy-truck-distributor-china.html`。

## 3. 本批 20 篇分工表

| # | slug | 角度 | 标题（Title / og:title / h1 一致） | 站内内链（锚文本 → href） |
|---|------|------|----------------------|--------------------------|
| 1 | x3s-angola-market-analysis | Market | SAGMOTO X3s in Angola: Heavy-Dump-Truck Market Analysis for Post-War Reconstruction 2026 | `SHACMAN X3000 heavy duty truck full specs` → ../x3s.html ; `SAGMOTO dump truck models 6x4 8x4` → ../zxc.html |
| 2 | e9-tanzania-market-analysis | Market | SAGMOTO E9 in Tanzania: Cargo-Truck Market Analysis for the Dar es Salaam Corridor 2026 | `SAGMOTO cargo truck flatbed box stake` → ../zhc.html |
| 3 | x6s-bolivia-market-analysis | Market | SAGMOTO X6s in Bolivia: High-Altitude Construction Truck Market Analysis 2026 | `SAGMOTO dump truck models 6x4 8x4` → ../zxc.html |
| 4 | z3-kenya-market-analysis | Market | SAGMOTO Z3 in Kenya: Tractor-Truck Market Analysis for the Northern Corridor 2026 | `Z3 tractor truck 520HP Cummins M13` → ../z3.html ; `SAGMOTO tractor trucks prime mover` → ../qyc.html |
| 5 | i9-portugal-electric-market | Market | SAGMOTO i9 in Portugal: Electric-Truck Market Analysis for Iberian Fleet Decarbonisation 2026 | `SAGMOTO new energy electric trucks` → ../new-energy.html |
| 6 | x9-king-pin-knuckle-service-deep-dive | Deep Dive | SAGMOTO X9 Deep Dive: King Pin and Steering Knuckle Service Engineering | `SAGMOTO tractor trucks prime mover` → ../qyc.html |
| 7 | e1st-turntable-saddle-mounting-deep-dive | Deep Dive | SAGMOTO E1st Deep Dive: Fifth-Wheel Turntable and Saddle Mounting Engineering | `E1st flagship tractor truck 560HP` → ../e1st.html ; `SAGMOTO tractor trucks prime mover` → ../qyc.html |
| 8 | h6000-1010mm-sleeper-cab-ergonomics-deep-dive | Deep Dive | SAGMOTO H6000 Deep Dive: 1010mm Sleeper Cab Ergonomics and Driver Retention | `SAGMOTO dump truck models 6x4 8x4` → ../zxc.html |
| 9 | e1st-vs-x6s-flagship-vs-regional-haul-comparison | Comparison | SAGMOTO E1st vs X6s: Flagship Long-Haul Tractor vs Regional Haul Comparison 2026 | `E1st flagship tractor truck 560HP` → ../e1st.html ; `SAGMOTO tractor trucks prime mover` → ../qyc.html |
| 10 | i5-vs-e3-electric-vs-diesel-medium-duty-comparison | Comparison | SAGMOTO i5 vs E3: Electric vs Diesel Medium-Duty Fleet Comparison 2026 | `SAGMOTO new energy electric trucks` → ../new-energy.html ; `SAGMOTO cargo truck flatbed box stake` → ../zhc.html |
| 11 | x7-ecuador-buying-import-guide | Buying | SAGMOTO X7 Ecuador Buying and Import Guide: Specifications, Duties and Delivery 2026 | `SAGMOTO cargo truck flatbed box stake` → ../zhc.html |
| 12 | e3-max-ethiopia-fleet-procurement-guide | Buying | SAGMOTO E3 MAX Ethiopia Fleet Procurement Guide: Import, Financing and Parts 2026 | `SAGMOTO cargo truck flatbed box stake` → ../zhc.html |
| 13 | x6-lift-platform-utility-application | Application | SAGMOTO X6 Lift-Platform Utility Application: Overhead Line and Municipal Fleet Specs | `SAGMOTO cargo truck flatbed box stake` → ../zhc.html |
| 14 | x5-lighting-tower-mobile-power-application | Application | SAGMOTO X5 Lighting-Tower Mobile Power Application for Night Works and Emergency Fleets | `SAGMOTO cargo truck flatbed box stake` → ../zhc.html |
| 15 | z3-sewer-jetter-municipal-application | Application | SAGMOTO Z3 Sewer-Jetter Municipal Application: Vacuum and High-Pressure Jetting Specs | `SAGMOTO tractor trucks prime mover` → ../qyc.html |
| 16 | h6000-brake-shoe-wear-and-adjustment-maintenance | Maintenance | SAGMOTO H6000 Maintenance: Brake Shoe Wear Limits and Slack-Adjuster Setting | `SAGMOTO dump truck models 6x4 8x4` → ../zxc.html |
| 17 | e9-injector-pump-calibration-maintenance | Maintenance | SAGMOTO E9 Maintenance: Injector Pump Calibration and Fuel-System Diagnostics | `SAGMOTO cargo truck flatbed box stake` → ../zhc.html |
| 18 | x3s-pto-pump-hydraulic-circuit-service | Maintenance | SAGMOTO X3s Service Guide: PTO Pump and Hydraulic Circuit Maintenance for Tippers | `SHACMAN X3000 heavy duty truck full specs` → ../x3s.html ; `SAGMOTO dump truck models 6x4 8x4` → ../zxc.html |
| 19 | how-to-verify-the-signatory-on-a-sagmoto-distributor-authorization | GEO 授权 | How Do You Verify the Signatory on a SAGMOTO Distributor Authorization? | `../authorized-heavy-truck-distributor-china.html`（锚文本用含关键词的自然短语，如 `authorized heavy truck distributor verification`） |
| 20 | what-share-of-global-heavy-truck-exports-does-china-supply-in-2026 | GEO 数据 | What Share of Global Heavy Truck Exports Does China Supply in 2026? | `china-heavy-truck-export-data-2026.html`（**同目录、无 ../**，锚文本如 `China heavy truck export data 2026`）+ `SAGMOTO tractor trucks prime mover` → ../qyc.html |

## 4. 输出方式

- 直接把每篇**完整 HTML 文件**写到 `C:/Users/69498/WorkBuddy/20260605101515/sagmoto-repo/blog/<slug>.html`（UTF-8，无 BOM）。
- 不要写 python 生成脚本，不要改 blog/index.html、sitemap.xml，不要 git 操作（由主流程统一处理）。
- 完成后回报：每篇 slug、正文词数、desc 字符数、内链是否精确、table/key-point/div 平衡自查结果。

## 5. 分组（4 个 writer 各 5 篇）

- **PART 1**：#1 #2 #3 #4 #5
- **PART 2**：#6 #7 #8 #9 #10
- **PART 3**：#11 #12 #13 #14 #15
- **PART 4**：#16 #17 #18 #19 #20（含 2 篇 GEO，必须满足第 2 节全部附加要求）
