# The first-class decision — interactive article 1.0

The final article presents the target system, modeling goals, hedonic-choice strategy, implemented cash flows, findings, and reflection in the author's voice. The passenger and DCF engines remain unchanged from v0.7. The written results describe fixed cases; interactive figures share the reader's current settings. Rival reactions are discussed in prose only, not implemented as a game or competitor-control panel.

The reading path introduces cabin space, passenger choices, the DCF, pricing, and demand scenarios. Detailed investment controls and route results are collapsed at the end. A reset returns to the $150, five-year reference case. The price chart displays $50–$225, while the surcharge control and recorded full price scan extend to $350. Reported best prices use a $5 grid; the fine $112 result is explicitly conditional.

The paper is available in Word and PDF alongside an offline HTML model. The article and paper share `src/article.json`. Reproduce the paper data with `node scripts/article_results.mjs`; create the document with `scripts/create_paper.py OUTPUT_DIRECTORY` using the bundled document runtime, then render it to PDF. `scripts/build.py` creates the browser and standalone views. Some less-used engine options remain in the source/input exports rather than in the simplified UI.

## Model documentation (v0.7 engine)


An interactive, browser-local demand and 5/7/10-year incremental investment model for a hypothetical established domestic budget airline. The v0.5 demand mechanism is preserved, with an explicit economy-seat layout sensitivity; v0.6 adds conversion, cash costs, tax assumptions, investment timing, renewal, working capital and NPV. The website is a private working model; integration into vallabhbaldwa.com is a later stage.

## Run and reproduce

No npm dependencies or backend are needed. Use Python 3 and a modern Node.js installation:

```sh
python3 scripts/build.py
node tests/model.test.mjs
node tests/dcf.test.mjs
```

Serve `dist/` with a static web server, or open `dist/Airline_Investment_Lab.html` directly in a browser. The standalone file contains the same calculation engine, input data and UI. The hosted page has CSV and assumptions downloads. Run the build again after editing the source UI or data; tests write audit outputs in `outputs/`.

`src/model.mjs` is the demand engine and `src/dcf.mjs` is the valuation engine, both shared by browser and tests. `data/financial_baseline.json` and `data/quarterly_baseline_capacity.csv` are frozen source inputs; their SHA-256 hashes are checked by the build. `data/assumptions.json` holds the disclosed demand assumptions. `scripts/build.py` produces the 144 route-quarter browser records and portable page.

## What is held fixed

The v0.3 airline has 30 Boeing 737-800s, 36 airport pairs, 114 daily departures and 175 economy seats per aircraft. The normalized 365-day schedule provides 7,281,750 seats and carries 5,825,400 annual paid passengers at the calibrated reference. Net ticket receipts are $952,057,172.09, excluding the separate baseline ancillary-revenue line. All 144 route-quarter passenger cells reconcile to that baseline.

The test configuration has 12 first-class and 151 economy seats: each first seat displaces two economy seats. This is an illustrative space assumption, not an engineered cabin layout. The default first surcharge is $150 one-way. Frequencies, departure-time convenience, economy fares and rival supply stay fixed. Both carriers' first products are assumed comparable.

## Passenger preferences and controls

Inspired by Chapter 20 of Scott E. Page's *The Model Thinker*, a passenger's perceived cost is fare minus their value for the first-class package. This is an assumption-led choice model, not an estimated hedonic regression.

| Group | Share in either pool | Reference extra WTP on a two-hour flight |
|---|---:|---:|
| Price-focused | 70% | $0–40 |
| Selective comfort | 25% | $40–100 |
| Strong comfort | 5% | $100–250 |

Values are uniform within groups before the selection adjustment described below. The duration multiplier is `0.5 + block_hours / 4`. The willingness-to-pay control then multiplies each individual value by 0.75–1.25. It changes neither fare nor group size. The volume control scales all route-quarter starting pools by 0.90–1.10 while retaining their seasonal pattern. Neither slider is automatically triggered by a measured macroeconomic variable. Scenarios are presets of the same controls, not separate mechanisms or estimated probabilities.

Existing customers are the saved served passengers in each route-quarter. The additional shopper pool is 10% of the remaining screened paid market, not 10% of our own customers or a guaranteed switching rate. The remaining 90% stay with rivals in this stage. All pools are disjoint and sum to the market; they are not new travelers added on top of it. This uses the historical served pattern, including its quarterly capacity caps, and does not estimate unobserved latent demand.

## How the reference choices remain consistent

There is no airline-loyalty dollar bonus. Rival economy is assumed to match our route's economy fare. Reference rival first is $250 above economy. These are **transparent test assumptions, not observed competitor cabin fares**. BTS' carrier-defined FareClass field is not standardized sufficiently to infer a trustworthy first-class fare from our extraction.

If a current economy passenger were willing to pay more than $250 extra for the same rival first product, they would already prefer that offer. We therefore condition existing-customer WTP on their starting economy choice: after duration scaling, replace each upper bound with `min(original upper bound, $250)`, retain its lower bound, and renormalize the fixed group weight uniformly over the surviving interval. Only the strongest-comfort group on routes longer than two hours is affected in this network. Rival shoppers retain the full ranges. This is a substantive selection assumption; matching the baseline does not validate it. The proposed unconditioned table was insufficient to reconcile all starting choices, so this is an explicit implementation refinement.

At identical economy offers, keep the observed starting carrier; conditioning on a booking is not evidence of loyalty. At identical first-class offers, evenly split tied shoppers using a persistent rank. Reference customer profiles and the conditioning ceiling stay fixed when changing scenario or rival-price assumptions. Recompute an economy-only comparison under **the same** travel volume, WTP and rival fare. This allows strong premium appetite to send some current customers to rivals if we do not introduce first class. Capturing those customers in the new cabin can be retention relative to that counterfactual, rather than newly acquired people.

## Allocation and calculation

Each active shopper ranks our economy, our first, rival economy and rival first. Own cabin capacity is enforced at route-quarter level. If preferred demand exceeds capacity, allocate seats proportionally and let rejected fractions try their next-ranked available option. Rival seats are assumed available. A shopper who prefers a premium cabin may move to rival first instead of downgrading to our economy. Equal-product assumptions can create a sharp demand change at the rival fare; do not interpret it as a measured real-market discontinuity.

Uniform distributions are integrated exactly by splitting ranges at all relevant utility crossings. No Monte Carlo draws or quantile grid are required. The before/after allocations use a common booking-priority quantile within each cohort; intersecting these allocation intervals gives a reconciled transition matrix. This is an allocation approximation, not a model of booking chronology or revenue management.

For each route-quarter:

```text
net economy fare = (gross economy fare − 15.10) / 1.075
net first fare = net economy fare + surcharge / 1.075
ticket receipts = economy passengers × net economy fare
                + first passengers × net first fare
incremental receipts = upgrade surcharge receipts
                     + full tickets from gained customers
                     − lost economy tickets
```

The $15.10 and 7.5% conversion preserve the original 2024 hypothetical nonstop tax convention. Ancillaries, changes in operating costs, conversion spending, downtime, working capital and profit taxes are not included in this demand stage. Do not add the receipt difference to baseline operating income and call it incremental profit.

## Initial results at the illustrative $150 surcharge

| Scenario | Volume | WTP | First occupancy | Incremental annual net ticket receipts |
|---|---:|---:|---:|---:|
| Reference | 1.00× | 1.00× | 55.2% | +$43.6m |
| Weaker travel | 0.90× | 1.00× | 49.7% | +$44.6m |
| Weaker premium appetite | 1.00× | 0.75× | 27.8% | +$16.5m |
| Stronger premium appetite | 1.00× | 1.25× | 76.4% | +$79.1m |
| Busy, price-conscious | 1.10× | 0.75× | 30.6% | −$19.2m |

The reference cabin carries 275,477 first-class passengers: 208,318 would otherwise choose our economy, and 67,159 come from the original rival-shopping pool. We lose 34,500 economy customers to rivals, giving a net increase of 32,658 passengers. The revenue bridge is +$29.1m upgrade receipts, +$20.5m gained-customer tickets, and −$5.9m lost economy receipts.

The weaker-travel case has slightly more incremental receipts than reference because fewer economy bookings are displaced; this does not mean its total airline revenue is higher. Likewise, lowering the rival premium can raise the incremental benefit of our cabin because the economy-only comparison becomes worse, even when our cabin's own sales do not change. Always inspect absolute receipts and the matched counterfactual together.

Consideration-pool sensitivities of 5%, 10% and 20% give approximately +$33.4m, +$43.6m and +$63.7m incremental receipts, respectively. These ranges show why the acquisition assumption requires testing, not why one rate is empirically correct. Rival-surcharge checks of $200/$250/$300 are saved separately and reuse frozen customer profiles; they are not strategic-response or game-theory results.

## Checks and limits

Automated checks reconcile all 144 baseline cells, total passenger mass, cabin capacities, matched before/after flow margins, net customer gains and the independent receipt bridge. A hand-calculated two-hour example checks willingness-to-pay shares. Tests also cover no cabin, zero premium value, competitor-dominated prices, zero external consideration, monotonic first-class sales with surcharge, tied first-class offers, fallback to rival first, and deterministic stress cases. Browser checks cover presets, slider keyboard behavior, reset, route filtering, CSV export and the standalone model.

These checks establish arithmetic and implementation consistency, not forecast accuracy. Preferences, the 10% pool, rival fare levels, aircraft conversions and product equivalence remain assumptions. Historical fare proxies are not cabin-specific, frequencies are planned, and annual route fares omit seasonal price variation. Capacity is aggregated quarterly; real day-of-week peaks and booking availability can cause more spill. The no-travel option, airline brand preferences, connections, schedule optimization and strategic rival capacity are omitted deliberately.

## Sources

- Scott E. Page, *The Model Thinker*, Chapter 20, “The Hedonic Competition Model,” supplied PDF pages 282–284. The model idea is used; its examples do not supply our passenger coefficients.
- [BTS T-100 Domestic Segment data](https://www.bts.gov/browse-statistical-products-and-data/bts-publications/data-bank-28ds-t-100-domestic-segment-data): 2024 route, equipment, departure and flight-time benchmarks.
- [BTS Origin and Destination Survey](https://www.bts.gov/topics/airlines-and-airports/origin-and-destination-survey-data): 2024 DB1B Q1–Q4 screened fare and paid O&D observations; 10% sample expanded once.
- [BTS FareClass warning](https://www.transtats.bts.gov/Fields.asp?gnoyr_VQ=FLM): carrier-defined codes may not follow a common standard and are not recommended for analysis.
- [Southwest 2024 Form 10-K](https://investors.southwest.com/sec-filings/all-sec-filings/content/0000092380-25-000024/luv-20241231.htm) and [BTS Form 41 / DB10](https://www.bts.gov/browse-statistical-products-and-data/db10): the frozen financial calibration.

Source lineage and the full original operating/financial extraction are preserved in the separate Airline Baseline Data Package. The v0.4 demand model in that historical package is superseded by this v0.5 engine.

## Five-year DCF implemented

`data/investment-assumptions.json` preserves the researched Stage 3 planning allowances. `data/valuation-methods.json` records the new conventions. None of the cost allowances or preference coefficients is a verified quote or empirical demand estimate.

Reference setup is $77.625m premium / $24.15m economy. At 8% real discounting and 25% assumed effective tax, five-year incremental NPVs are $2.623m and $16.330m. No post-Year-5 value is credited by default. These results are conditional, not total airline values. Both standalone packages are assumed financeable; a combined program is not modeled.

- Calculate the matched no-investment baseline for every demand scenario.
- Premium uses separate converted/unconverted/canceled departure cohorts per route-quarter. No cross-departure rescheduling is modeled. Conversion spans one or two years. All 30 aircraft cost money, including reserves.
- Downtime is lost ticket/ancillary revenue less avoided passenger/payment costs, fuel, 25% maintenance and 20% airport costs. Canceled bookings are not recaptured. The old $3.8m allowance is replaced; the reference calculation is $4.227m.
- Economy ticket realization, eligible cost savings and additional fuel efficiency ramp 50%, 85%, 100%, 100%, 100%; support costs start in full. A zero-benefit and adverse-revenue case are available.
- Setup payments and capital/expense classification come from itemized inputs. Initial physical/engineering assets use seven years; digital/revenue/operations assets five. Aircraft depreciation follows conversion. Renewals from Year 3 are 1%/2% of premium/economy initial CapEx; renewals have a five-year life and half-year first charge.
- Incremental FCF = operating cash change − launch expenses − cash tax change − CapEx − change in working capital. Depreciation affects the tax calculation but is not paid twice.
- Default taxes use the change in positive annual company operating-income proxies, limiting immediate tax benefits. This excludes carryforwards, statutory accelerated schedules, state apportionment, interest and nominal tax-basis erosion. Full immediate tax use is an alternative. Year-0 launch deductions are assumed available immediately, subject to the same capacity rule.
- Startup float remains committed through Year 5. No automatic liquidation, working-capital release, book-value realization or perpetuity. Optional remaining-value credits are explicit net after-tax dollar assumptions.

Thirty-five DCF cases check a hand-computed annuity, tax capacity, timing, cost reconciliation, route-quarter sums, one-time downtime treatment, terminal-credit discounting and stress cases. Existing demand checks still pass. These checks verify implementation, not economic truth. Local browser checks verified reference values, changing demand and economy execution, CSV download and the self-contained page.

Next: examine break-even and sensitivity results, then add competitor responses. Cabin engineering, vendor prices and empirical preferences remain unresolved. A full normal-form game requires both airlines' payoffs; it is not claimed here.


## v0.7 — evaluation period and detailed strategy view

The evaluation selector defaults to five years and offers seven or ten operating years, plus Year 0. Both strategy NPVs, the scenario table, charts and CSV/JSON exports use that common horizon. The separate investment selector changes only the annual/cumulative charts and detailed cash-flow table; both NPVs remain visible. Reset returns to five years and the first-class detail view.

Beyond Year 5, selected demand repeats with its seasonal pattern. Prices and costs remain in constant 2024 dollars. Fully realized economy benefits persist; premium benefits remain at their post-conversion level. This is a conditional persistence scenario, not a forecast or a claim that preferences will stay fixed.

A new major-refresh allowance pays the original capitalized systems cost in Year 6 and physical refurbishment cost in Year 8. Premium aircraft hardware/installation is spread across Years 8–9 if the initial conversion took two years. The default is 100% of each relevant initial capitalized cost, including contingency. An advanced 0–200% cost control scales both strategies' refresh allowances; zero is an optimistic no-cost stress. Initial shared engineering and expensed launch work are not repeated. Ongoing program support remains in operating costs. Routine 1%/2% annual capital additions remain separate from these major refurbishments. There is no modeled capacity expansion or benefit uplift from refresh.

Refresh assets use five-year (systems) or seven-year (equipment) depreciation and a half-year first charge. The existing assets finish their original depreciation schedules; refurbishment does not create disposal proceeds or a tax write-off. Refresh is assumed to fit planned maintenance and reserves, without additional flight cancellations. Timing, scale and availability are transparent judgment assumptions requiring validation, not measured useful lives or vendor quotes.

| Reference horizon | First-class NPV | Economy-improvement NPV | Higher NPV |
|---|---:|---:|---|
| 5 years | $2.623m | $16.330m | Economy |
| 7 years | $25.735m | $22.864m | First class |
| 10 years | $28.509m | $38.734m | Economy |

These differences depend materially on the refresh assumptions. The seven-year horizon ends before the large premium refurbishment; the ten-year horizon includes it. No remaining-value credit is included in these results. Optional credits move to the end of the selected horizon, but the user-entered amount is not automatically revalued. Startup working capital remains committed at every horizon.

Validation adds independent 5/7/10-year annuities, unchanged first-five-year cash flows, refresh amounts/timing, two-year cohort scheduling, refresh tax depreciation, end-of-horizon residual discounting, retained working capital, and long-horizon demand/tax stress cases. Reference outputs are in `outputs/dcf_horizon_comparison.csv` and `outputs/dcf_ten_year_cash_flows.csv`. `npvCashFlows` is the selected-horizon value; the legacy `npvFiveYear` field now explicitly retains only the first five operating years.
