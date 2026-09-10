<!--
============================================================================
TEMPLATE-INDUSTRY-RETAIL.md
============================================================================
Reusable playbook skeleton for RETAIL businesses (store-based merchants and
merchandise distributors): e.g. HD, LOW, WMT, TGT, COST, BJ, TJX, ROST, ULTA,
DG, DLTR, BBY, TSCO, WSM, DKS, KR, ACI, KSS, AEO, GAP ...

This template mirrors PLAYBOOKS/HD-PLAYBOOK.md / HD-PLAYBOOK.html section-for-section.

HOW TO USE
1. Copy this file to  PLAYBOOKS/<TICKER>-PLAYBOOK.md
2. Find/replace the placeholders:
      {{COMPANY}}      full legal name           {{TICKER}}        e.g. HD
      {{EXCHANGE}}     NYSE / Nasdaq             {{CIK}}           SEC CIK (see watchlist.json)
      {{FY_END}}       fiscal year-end          {{FY0}}           latest full FY label (e.g. FY2025)
      {{FY-1}} {{FY-2}}  prior FY labels         {{QTR0}}          latest reported quarter label
      {{PRICE}}        price at write-up        {{ASOF}}          write-up date
      {{SHARES}}       diluted shares, in billions (market cap ≈ price × {{SHARES}})
3. Delete every HTML comment block and every "GUIDANCE:" line once the section is filled.
4. Pull numbers ONLY from primary filings (10-K, 10-Q, 8-K earnings releases on SEC EDGAR:
   https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK={{CIK}}&type=10-K ).
   Note the filing URL for every table. Verify, don't estimate.
5. Keep the section order (1-11) — it mirrors HD-PLAYBOOK so playbooks stay comparable.
6. Companion HTML: build <TICKER>-PLAYBOOK.html from HD-PLAYBOOK.html (Bootstrap 5, sticky
   nav + logo.svg, numbered TOC, accent cards, step-boxes, dark "code-window" for the TTM
   block, yellow table headers, blue / light-blue striped rows). In the HTML:
   - embed the TradingView MediumWidget price chart (symbol "{{TICKER}}") in a centered
     white card ABOVE section 1 (reuse the block from charts-G2a.html);
   - the Scenario grid table is class="scenario-grid": grey/yellow header, rows colour-coded
     — pink for Bear + Low base, yellow for Base, green for Bull + Blue sky.

RETAIL-SPECIFIC MODELING NOTES
- The number that matters is COMPARABLE (same-store / same-club) SALES, split into
  TRAFFIC (transactions) vs TICKET (avg basket). Traffic up = real demand; ticket-only
  growth = inflation/mix and is lower quality.
- Watch the fiscal calendar: 52/53-week years and 13/14-week quarters distort y/y. Retailers
  restate comps to equalize weeks — use the comp number, not raw $ growth, for trend.
- Gross margin drivers: merchandise margin, markdowns/shrink, freight, mix (e-comm and
  distribution/wholesale usually dilute margin), promotions, tariffs/sourcing.
- SG&A: store labor (wage inflation), occupancy (mostly leased — check operating lease
  liabilities), advertising, D&A. Retail lives or dies on SG&A leverage vs comps.
- Inventory is the tell: inventory growth >> sales growth = future markdown risk.
  Track inventory turns and days-inventory vs history.
- SEGMENT REPORTING (Note 2 in most 10-Ks): many retailers report ONE reportable segment.
  Watch for an "Other" / non-reportable operating-segment bucket that holds an acquired
  DISTRIBUTION or WHOLESALE business — that is where blended gross/operating margin gets
  diluted and where purchase-accounting intangible amortization lands. The same note carries
  net sales disaggregated by product line / merchandising department / geography, and
  long-lived assets by geography — capture all of it in Section 3.
- Cash returns: dividend + buyback. Many retailers lease stores, so use EV that includes
  operating-lease liability (or capitalize rent at ~8x) and look at FCF yield, not just P/E.
- MARKET CAP moves 1:1 with price only while the share count is stable. A buyback PAUSE
  (common while a big acquisition is digested) keeps the price × shares multiplier roughly
  constant; a resumed buyback bends it down over time.
- Seasonality: Q4 (holiday) is the profit quarter for general/apparel retail; Q2 (spring)
  for home improvement & garden. One soft quarter isn't a thesis; the guided-year is.
============================================================================
-->

# {{TICKER}} — {{COMPANY}} — PLAYBOOK

**Industry group:** Retail → _{{sub-segment: home improvement / mass / warehouse club / off-price / specialty / grocery / apparel / dollar}}_
**Ticker:** {{TICKER}} ({{EXCHANGE}}) · **SEC CIK:** {{CIK}} · **HQ:** _{{city, state}}_ · **Fiscal year:** ends _{{FY_END}}_ ({{FY0}} ended _{{date}}_)
**Playbook date:** {{ASOF}} · **Price at write-up:** ${{PRICE}} · **Shares out:** ~{{SHARES}}B · **Market cap:** ~$_{{B}}_ (≈ price × {{SHARES}}B shares)
**Primary filings used:**
- 10-Q, quarter ended _{{date}}_ ({{QTR0}}): _{{URL}}_
- 10-K, fiscal year ended _{{date}}_ ({{FY0}}): _{{URL}}_
- 10-K, fiscal year ended _{{date}}_ ({{FY-1}}): _{{URL}}_
- {{QTR0}} earnings release (8-K): _{{URL}}_
- Prior-quarter / prior-year earnings release: _{{URL}}_

> ⚠️ Figures transcribed from the filings above and cross-checked. Re-verify against source documents before acting. Price, multiples and analyst targets are as of {{ASOF}} and move daily. Research aid only, not investment advice.

---

📈 **Price chart:** _{{the HTML playbook embeds an interactive TradingView chart (symbol {{TICKER}}) above this section. In the .md, state the 12-month path: ~$__ a year ago ({{month/yr}}) → ~$__ low ({{month/yr}}) → ~$__ now.}}_

---

## 1. How {{COMPANY}} Makes Money

<!-- GUIDANCE: 3-6 short paragraphs. Answer concretely, with numbers where the filing gives them. -->

**What it sells and to whom.**
_{{One paragraph: format (big-box / club / small-box / off-price / e-comm), footprint (store count, countries, avg store size), core merchandise categories, and the customer (income tier, DIY vs Pro/B2B, member vs non-member).}}_

**Revenue engine — customer pools** _(adapt rows to the business — DIY / DIFM / Pro for home improvement; member vs non-member for clubs; etc.)_

| Customer | Who | What drives their spend |
|---|---|---|
| _{{pool 1}}_ | _{{...}}_ | _{{...}}_ |
| _{{pool 2}}_ | _{{...}}_ | _{{...}}_ |
| _{{pool 3}}_ | _{{...}}_ | _{{...}}_ |

**Revenue lines.**
| Line | What it is | ~% of revenue | Margin character |
|---|---|--:|---|
| Merchandise / net sales | _..._ | _..._ | _..._ |
| Membership / loyalty fees | _..._ | _..._ | high-margin, recurring |
| Services (install, delivery, warranty, credit) | _..._ | _..._ | _..._ |
| Wholesale / distribution / B2B | _..._ | _..._ | lower gross margin |
| E-commerce (may be reported within merchandise) | _..._ | _..._ | _..._ |
| Other (real estate, media/retail-media, gift card breakage) | _..._ | _..._ | _..._ |

**Merchandising & brands.** _{{Number of departments/categories; private-label / owned-brand penetration and why it matters for margin; key national brands or exclusives.}}_

**Store economics.** _{{Owned vs leased %; operating-lease liability $; new-store cadence and payback; remodel program; selling square footage; sales per square foot.}}_

**Strategic initiatives.** _{{2-5 bullets: e.g. Pro/B2B ecosystem, supply-chain automation, membership growth, retail media, international, M&A roll-up. Note any recent acquisitions with price and rationale — and whether they dilute margin.}}_

**Capital allocation (stated priority order).** _{{1) reinvest, 2) dividend, 3) buyback — note current dividend $/yr, payout ratio, buyback authorization and whether active or paused, and why.}}_

---

## 2. Income Statement — Full Year (from 10-K)

**Consolidated Statements of Earnings / Operations — $ millions except per-share**

| Line | {{FY0}} (ended _{{date}}_) | {{FY-1}} | {{FY-2}} |
|---|--:|--:|--:|
| Net sales / total revenue | | | |
| Membership & other income _(if broken out)_ | | | |
| Cost of sales / cost of goods sold | | | |
| **Gross profit** | | | |
| SG&A / operating, selling & admin | | | |
| Depreciation & amortization _(if separate line)_ | | | |
| Pre-opening / impairment / restructuring _(if any)_ | | | |
| **Operating income** | | | |
| Interest expense | | | |
| Interest / investment income | | | |
| Other (income) expense, net | | | |
| **Pre-tax earnings** | | | |
| Income tax provision | | | |
| **Net earnings** | | | |
| Diluted EPS | | | |
| Diluted weighted-avg shares | | | |

**Margins & returns**

| Metric | {{FY0}} | {{FY-1}} | {{FY-2}} |
|---|--:|--:|--:|
| Gross margin % | | | |
| SG&A % of sales | | | |
| Operating margin % | | | |
| Net margin % | | | |
| Return on invested capital (ROIC) | | | |
| Effective tax rate | | | |

**Read-through (3-5 sentences):** _{{Was revenue growth organic (comps + new units) or acquired? Where did margin move and why — merchandise margin, mix, wage/occupancy deleverage, freight, tariffs? Note any week-count distortion (53rd week). Is the earnings trend up, flat, or down, and is that a demand story or a cost story?}}_

---

## 3. Segment Information (from 10-K Note 2 / "Segment Reporting")

<!-- GUIDANCE: Many retailers report a SINGLE reportable segment. Capture (a) how the CODM
     defines segments, (b) any "Other" / non-reportable operating segments (often an acquired
     distribution or wholesale business — this is where margin dilution and purchase-accounting
     intangible amortization hide), (c) the segment P&L, (d) the consolidated reconciliation,
     (e) net sales disaggregated by product line / merchandising department, (f) long-lived
     assets by geography. If there is truly one segment and no disaggregation beyond a
     revenue-by-category table, keep only the product-line table and state
     "single reportable segment; no further segment detail disclosed." -->

**Segment structure.** _{{Reportable segment(s) and what they contain; geographies aggregated
into one segment and why; any "Other" / non-reportable operating segments and why they fall
below ASC 280 thresholds (name each operating segment / line of business); which metric the
CODM (name the role) manages to; whether assets are reviewed by segment or only company-wide.}}_

**Reportable ("core") segment — P&L ($ millions)**

| Line | {{FY0}} | {{FY-1}} | {{FY-2}} |
|---|--:|--:|--:|
| Net sales | | | |
| Cost of sales | | | |
| SG&A | | | |
| Depreciation & amortization | | | |
| **Operating income** | | | |
| Operating margin % | | | |

**Core segment vs. "Other" → Consolidated ($ millions)** _(only if an "Other" bucket exists; else skip)_

| | Core {{FY0}} | Other {{FY0}} | Consol. {{FY0}} | Core {{FY-1}} | Other {{FY-1}} | Consol. {{FY-1}} |
|---|--:|--:|--:|--:|--:|--:|
| Net sales | | | | | | |
| Operating income | | | | | | |
| Interest / other (income) expense, net | | | | | | |
| Interest expense | | | | | | |
| **Pre-tax earnings** | | | | | | |
| Depreciation & amortization | | | | | | |

- **Margin-dilution check:** "Other" did $_{{}}_ of net sales for only $_{{}}_ of operating income (~_{{x}}_% margin) vs the core segment's ~_{{x}}_%. Purchase-accounting intangible amortization in "Other" was $_{{}}_ ({{FY-1}}: $_{{}}_).

**Net sales by major product line / category ($ millions)**

| Product line (merchandising departments) | {{FY0}} | {{FY-1}} | {{FY-2}} |
|---|--:|--:|--:|
| _{{line 1}}_ | | | |
| _{{line 2}}_ | | | |
| _{{line 3}}_ | | | |
| **Core segment net sales** | | | |
| "Other" / acquired net sales | | | |
| **Total net sales** | | | |

**Net sales by merchandising department ($ millions; % of total net sales)** _(if disclosed — one row per department)_

| Department | {{FY0}} $ | {{FY0}} % | {{FY-1}} $ | {{FY-1}} % | {{FY-2}} $ | {{FY-2}} % |
|---|--:|--:|--:|--:|--:|--:|
| _{{department}}_ | | | | | | |
| … | | | | | | |
| **Core segment** | | | | | | |
| "Other" | | | | | | |
| **Total** | | | | | | |

**Net property & equipment (or long-lived assets) by geography ($ millions)** _(if disclosed)_

| | _{{date FY0}}_ | _{{date FY-1}}_ | _{{date FY-2}}_ |
|---|--:|--:|--:|
| Domestic | | | |
| International | | | |
| **Total** | | | |

**Read-through:** _{{Is the core segment growing organically, or is all reported "growth" acquired / lower-margin distribution? Which categories/departments are up vs down, and does that fit the demand thesis (discretionary / big-ticket weak, staples / small-project resilient)?}}_

---

## 4. Income Statement — Latest Quarter & YTD (from 10-Q)

**{{QTR0}} — _{{13/14}}_ weeks — $ millions except per-share**

| Line | {{QTR0}} (_{{date}}_) | Prior-year qtr (_{{date}}_) | Δ |
|---|--:|--:|--:|
| Net sales / total revenue | | | |
| Cost of sales | | | |
| **Gross profit** | | | |
| SG&A | | | |
| D&A _(if separate)_ | | | |
| **Operating income** | | | |
| Interest expense | | | |
| Income tax provision | | | |
| **Net earnings** | | | |
| Diluted EPS | | | |
| Diluted shares | | | |

**YTD (_{{N}}_ weeks)** — _{{same columns}}_

**Quarterly commentary (from MD&A / earnings call):**
- Comparable sales: **_{{x%}}_** (vs _{{prior}}_); split → transactions **_{{x%}}_**, average ticket **_{{x%}}_**. _(Traffic vs ticket quality note.)_
- E-commerce / digital: **_{{x%}}_**, now _{{x%}}_ of sales.
- Gross margin bridge: _{{merch margin, markdowns, shrink, freight, mix, tariffs — call out any one-time items like tariff refunds/charges and treat as non-recurring when normalizing}}_.
- SG&A: _{{grew faster / slower than sales; wage & occupancy; leverage or deleverage}}_.
- Segment / acquisition contribution: _{{$ and % from acquired units}}_.
- Guidance change: _{{raised / cut / reaffirmed — new ranges}}_.

**Trailing-twelve-months (TTM) — derived: {{FY0}} − prior-YTD + current-YTD**

| Metric | TTM |
|---|--:|
| Net sales | |
| Operating income (margin %) | |
| Net earnings | |
| Diluted EPS | |

---

## 5. Balance Sheet & Cash Flow

**Balance sheet — $ millions** _(two period-ends so the reader can compare)_

| Item | _{{date FY0}}_ ({{FY0}}) | _{{date FY-1}}_ ({{FY-1}}) | Δ |
|---|--:|--:|--:|
| Cash & equivalents + short-term investments | | | |
| Receivables, net | | | |
| Merchandise inventories | | | |
| Total current assets | | | |
| Net property & equipment | | | |
| Operating lease right-of-use assets | | | |
| Goodwill + intangibles | | | |
| **Total assets** | | | |
| Short-term debt / commercial paper | | | |
| Accounts payable | | | |
| Current portion of long-term debt | | | |
| Long-term debt | | | |
| **Total debt (incl. finance leases)** | | | |
| Operating lease liabilities (current + long-term) | | | |
| Total liabilities | | | |
| **Total stockholders' equity (deficit)** | | | |

**Cash flow — $ millions**

| Item | {{FY0}} | {{FY-1}} | Δ |
|---|--:|--:|--:|
| Net cash from operations | | | |
| Capital expenditures | | | |
| **Free cash flow (OCF − capex)** | | | |
| Dividends paid | | | |
| Share repurchases | | | |
| Acquisitions | | | |
| Long-term debt issued / (repaid), net | | | |

- **Leverage:** net debt _${{B}}_ ({{FY0}}) vs _${{B}}_ ({{FY-1}}); **net debt / TTM EBITDA ≈ _{{x}}_**; lease-adjusted ≈ _{{x}}_. Credit rating: _{{}}_.
- **Equity note:** _{{Direction and driver — retained earnings rebuilding vs buybacks grinding it down; if thin/negative, say ROE/ROIC optics are less useful than FCF yield.}}_
- **Working capital:** inventory _{{grew/shrank}}_ _{{x%}}_ vs sales _{{x%}}_ → _{{markdown risk / clean / acquisition-driven}}_. Inventory turns _{{x}}_ vs _{{x}}_ prior.
- **FCF bridge:** FCF _{{rose/fell}}_ $_{{}}_B y/y on _{{OCF driver}}_ vs _{{capex}}_. Dividends now ≈ _{{% of FCF}}_ (was _{{%}}_ in {{FY-1}}).
- **Dividend:** $_{{/sh/yr}}_ (_{{yield at $PRICE}}_%); payout ≈ _{{% of EPS}}_. Streak: _{{n}}_ years of increases.
- **Buyback:** $_{{B}}_ remaining authorization; _{{active / paused since ___ because ___}}_. _(Resumption = EPS tailwind + balance-sheet-comfort signal.)_

---

## 6. Business Results / KPIs

| KPI | {{FY-1}} | {{FY0}} | {{QTR0}} | Note |
|---|--:|--:|--:|---|
| Comparable sales — total | | | | |
| Comparable sales — domestic | | | | |
| Comp transactions (traffic) | | | | **positive = real demand** |
| Comp average ticket | | | | |
| Total customer transactions (M) | | | | |
| Average ticket ($) | | | | |
| E-commerce % of sales | | | | growing ~_{{x}}_× total |
| Store / club / unit count | | | | _{{+n new / yr}}_ |
| Selling square footage (M) | | | | |
| Sales per square foot ($) | | | | |
| Inventory turns | | | | |
| Members / loyalty members (M) & renewal rate | | | | _(club/membership models)_ |
| Market share (stated) | | | | |

**Demand backdrop (2-4 sentences):** _{{Macro drivers specific to this retailer's basket: housing turnover & mortgage rates (home improvement, furnishings), real wage growth & consumer confidence (discretionary), trade-down behavior (off-price, club, dollar), gas prices (trip consolidation), weather. State where the consumer is and which of this retailer's categories are working vs deferred.}}_

---

## 7. The Last 12 Months — The Story ({{ASOF}} minus 12 months → {{ASOF}})

<!-- GUIDANCE: The narrative that ties price action to fundamentals. Build it as
     SETUP -> LEG 1 -> LEG 2 -> WHERE IT LEFT THE NARRATIVE. Reference the user's own price
     path ("$X one year ago -> $Y low in <month> -> $Z now"). Anchor each leg to a specific
     earnings print / guidance event and the macro backdrop, and note the multiple (P/E) at
     each point so the re-rating is explicit. In the HTML these legs render as step-boxes. -->

**The setup (~12 months ago, stock ~$_{{}}_ / ~_{{x}}_× fwd EPS):** _{{What was the market pricing in?}}_

**Leg 1 — _{{de-rating / re-rating}}_ (_{{months}}_, $_{{}}_ → $_{{}}_):**
- _{{Earnings event}}_: _{{what the print showed vs expectations — comps, margin, EPS, guidance}}_.
- _{{Macro}}_: _{{rates, consumer, tariffs}}_.
- Multiple moved from ~_{{x}}_× to ~_{{x}}_×.

**Leg 2 — _{{stabilization / continued move}}_ (_{{months}}_, $_{{}}_ → $_{{}}_):**
- _{{Earnings event(s)}}_: _{{inflection or confirmation}}_.
- _{{Catalyst}}_: _{{rate expectations, buyback resumption, category recovery}}_.

**Where that leaves the narrative:** _{{1 short paragraph. What is priced in now? What is the live debate (timing/magnitude of recovery, margin durability, market-share shift)? What would resolve it?}}_

---

## 8. Valuation Framework — Upside / Downside at a Price Point

**Anchors (at ~$_{{PRICE}}_):**

| Reference | Value |
|---|--:|
| Price now | $_{{PRICE}}_ |
| TTM P/E | _{{x}}_× |
| Forward P/E ({{FY0}}+1 est. EPS $_{{}}_) | _{{x}}_× |
| EV / EBIT (EV incl. lease liability) | _{{x}}_× |
| Dividend yield | _{{x}}_% |
| FCF yield (TTM FCF / market cap) | _{{x}}_% |
| 10-yr forward P/E range | ~_{{low}}_× (_{{yr}}_) to ~_{{high}}_× (_{{yr}}_); "normal" ~_{{mid}}_× |
| Price 12 months ago | $_{{}}_ (~_{{x}}_×) |
| 52-week low / high | $_{{}}_ / $_{{}}_ |
| Sell-side avg / range target | $_{{}}_ ($_{{}}_–$_{{}}_) |

### Market cap at each price point

_{{COMPANY}}_ has **~{{SHARES}}B diluted shares**, so **market cap ($B) ≈ share price ($) × {{SHARES}}** — e.g. at **$_{{}}_ → ~$_{{}}_B**.

| Share price | Market cap | Note |
|---:|---:|---|
| $__ | ~$__B | Bear-case low |
| $__ | ~$__B | Bear-case high |
| $__ | ~$__B | Low-base range |
| $__ | ~$__B | Recent low / support |
| ${{PRICE}} | ~$__B | Price at write-up |
| $__ | ~$__B | Base-case high |
| $__ | ~$__B | Bull-case range |
| $__ | ~$__B | Blue-sky range |

_(The multiplier holds near constant only while buybacks are paused; a resumed buyback shrinks the share count and raises the market cap implied by any given price.)_

### Scenario grid

<!-- GUIDANCE: pick an EPS for a forward year (1-2 yrs out) under each scenario, apply a
     defensible multiple from THIS stock's own history, and show implied price + % vs current.
     Keep 5 rows. Be explicit about what each scenario assumes for comps and margin.
     HTML: this table is class="scenario-grid" — pink Bear + Low base, yellow Base, green
     Bull + Blue sky. -->

| Scenario | Earnings assumption | Multiple | Implied price | vs $_{{PRICE}}_ |
|---|---|--:|--:|--:|
| **Bear** — _{{comps negative, margin leaks, promo war, one-time tailwind reverses}}_ | _{{FY}} EPS $__ | __× | **$__** | _−__%_ |
| **Low base** — _{{grind continues, comps ~flat, EPS ~flat}}_ | EPS $__ | __× | **$__** | _−__%_ |
| **Base** — _{{modest recovery, comps +low-single, SG&A stabilizes}}_ | EPS $__ | __× | **$__** | _±__%_ |
| **Bull** — _{{demand recovers, operating leverage, buyback back on}}_ | EPS $__ | __× | **$__** | _+__%_ |
| **Blue sky** — _{{share gains + full margin recovery}}_ | EPS $__ | __× | **$__** | _+__%_ |

### How to use it
- **Downside risk from $_{{PRICE}}_ ≈ _{{__%}}_** (to the bear zone $__–$__; nearer soft floor at the recent low ≈ $__ / _−__%_).
- **Upside potential from $_{{PRICE}}_ ≈ _{{__%}}_** over _{{1-2}}_ years if _{{the key thesis}}_ plays out, plus ~_{{__%}}_/yr dividend.
- **Skew:** _{{symmetric / favorable / unfavorable}}_ near-term; _{{favorable}}_ over 2+ years *if* _{{condition}}_. The stock _{{is / is not}}_ cheap on absolute FCF yield.
- **Better entry:** risk/reward improves near **$__–$__** (~_{{x}}_× trough EPS, ~_{{__%}}_ yield) — around _{{reference: prior low / support}}_.
- **Trim / avoid zone:** above **$__–$__** without an actual earnings re-acceleration (re-rates to ~_{{x}}_× on unproven recovery).

---

## 9. Bull vs. Bear — One Screen

<!-- HTML: render as a two-column table with a green "Bull" header and a red "Bear" header. -->

| Bull | Bear |
|---|---|
| _{{comp trend}}_ | _{{traffic vs ticket quality — is growth just price/mix?}}_ |
| _{{category / macro tailwind + call option}}_ | _{{macro headwind persists}}_ |
| _{{share-gain / ecosystem / membership engine}}_ | _{{margin dilution: mix, acquired distribution, e-comm}}_ |
| _{{cash generation, yield, buyback optionality}}_ | _{{payout stretch / buyback paused / thin equity}}_ |
| _{{operator quality, ROIC, scale moat}}_ | _{{operating margin vs own history}}_ |
| _{{multiple already de-rated}}_ | _{{still not a value price on FCF yield}}_ |
| _{{recent one-time tailwind}}_ | _{{that tailwind is non-recurring / reverses}}_ |

---

## 10. Catalysts / What to Watch

- **Quarterly comps** — need _{{traffic}}_ to turn positive to confirm demand recovery. Next prints: {{QTR0}}+1 ~_{{month}}_, +2 ~_{{month}}_.
- **_{{Category macro driver}}_** — _{{mortgage rates / real wages / trade-down / gas}}_.
- **Operating margin trajectory** — SG&A growth vs comps; guided range _{{}}_. Stabilization = thesis working.
- **Buyback resumption / pace** — signal on balance-sheet comfort; EPS tailwind.
- **Inventory vs sales** — divergence = markdown risk next 1-2 quarters.
- **_{{Acquisition / "Other" segment}}_** — organic growth & margin, synergy realization, further intangible amortization.
- **Tariffs / sourcing** — refunds vs new cost; country-of-origin exposure.
- **Next full-year guidance (_{{month}}_)** — the market's real referendum on the recovery.

---

## 11. Sources

- 10-Q {{QTR0}}: _{{URL}}_
- 10-K {{FY0}}: _{{URL}}_
- 10-K {{FY-1}}: _{{URL}}_
- {{QTR0}} & prior earnings releases (8-K): _{{URLs}}_
- Investor Relations: _{{URL}}_
- SEC EDGAR (all filings): https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK={{CIK}}&type=10-K

---

*This playbook is a research aid, not investment advice. Verify every number against primary filings. Prices, multiples, and analyst targets are as of {{ASOF}} and change continuously.*
