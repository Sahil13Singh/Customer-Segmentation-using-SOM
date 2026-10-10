# Gift Shop Guest Channel: Pseudo-Customers and SOM Segmentation — Summary

As of 25 Sep 2026. Companion to `Gift_Shop_SOM_Summary.md` (24 Sep 2026). Built from two new notebooks in Downloads: `Guest_Pseudo_Customers.ipynb` (salvage and link the rows with no Customer ID) and `Guest_Pseudo_Customer_SOM.ipynb` (SOM on the resulting pseudo-customers, plus a like-for-like reference SOM on identified customers). Data: `retail.csv`, 1,067,371 line items, Dec 2009 to Dec 2011.

Every figure about pseudo-customers is an estimate produced by a linking rule and is labelled as such. No pseudo-customer has been given a real Customer ID, and pseudo-customers were never mixed with identified customers in a single map.

## Decisions and assumptions behind this analysis

Decisions taken by the analyst on 25 Sep 2026:

| # | Decision |
| --- | --- |
| 1 | Link invoices into probable repeat shoppers (option B), not just basket-level analysis |
| 2 | A repeat purchase is defined as a second purchase within the same calendar month |
| 3 | Pseudo-customers are kept separate from identified customers at all times |
| 4 | Returns (cancellation invoices) are a feature of the pseudo-customer |
| 5 | Very large invoices are batch orders, not one shopper |
| 6 | All five section-9 analyses from the previous document are produced |

Assumptions delegated to the notebook, each a parameter in cell 2 of `Guest_Pseudo_Customers.ipynb`:

| Assumption | Value | Why |
| --- | --- | --- |
| Split-invoice merge | Invoices with the same timestamp to the second and the same country are one order | 231 invoices merged; nobody places two web orders in the same second |
| Batch threshold | An order with more than 50 product lines is a batch | Identified customers have a median of 12 lines; the guest 90th percentile is 234 |
| Linking rule | Same country, same calendar month, at least 2 shared stock codes, transitive | Country and month are the only hard keys; product overlap is the only behavioural signal. Sensitivity at 1, 2 and 3 shared items is reported |
| Return attribution | Cancellation attaches to the most recent order in the same country within 60 days that shares at least one product | Typical UK giftware return window |
| Product line | `StockCode` matching `^\d{5}` | Same rule as the previous document |

## Notebook review

`Guest_Pseudo_Customers.ipynb` (35 cells): loads and classifies every line once (product, cancellation, postage, fee, zero-price adjustment), isolates the 243,007 unattributed rows, merges split invoices into orders, flags batches, links orders into pseudo-customers with a sparse order-by-product matrix and connected components, attaches returns, then runs channel P&L, product demand versus trade, seasonality with a lead-lag test, K-Means basket clustering and the repeat-rate estimate. Exports six CSVs.

`Guest_Pseudo_Customer_SOM.ipynb` (22 cells): builds an 11-feature table per pseudo-customer (recency, orders, revenue, AOV, lines, distinct products, units per line, average price, Q4 share, return rate, postage flag), log-transforms the skewed seven, standard-scales, trains a 13x13 MiniSom (Gaussian, sigma 1.5, learning rate 0.5, 10,000 iterations, PCA initialisation, seed 42), clusters the codebook with K-Means choosing k by silhouette, names clusters from component planes, overlays country and category mix, then fits a 20x20 reference SOM on the 5,852 identified customers with the identical feature set. Exports five CSVs including a management view where every pound of product revenue is assigned.

Map quality:

| Map | Grid | Quantisation error | Topographic error | k (silhouette) |
| --- | --- | --- | --- | --- |
| Pseudo-customers | 13x13 | 0.754 | 0.147 | 4 (0.378) |
| Identified reference | 20x20 | 1.000 | 0.208 | 4 (0.269) |

Both topographic errors are under 0.25, so neighbouring cells can be read as similar customers. The identified map's higher quantisation error reflects its wider spread of behaviour, not a worse fit.

## 1. Current state: what is actually in the unattributed rows

The single most important finding is that the "guest channel" as described in the previous document does not exist in the shape assumed. Of the 8,752 unattributed invoices, only 2,922 contain a saleable product line.

| Component of the 243,007 unattributed rows | Rows | Invoices | Value |
| --- | --- | --- | --- |
| Product sales (positive price, not cancelled) | 234,245 | 2,922 | £2.67M |
| Cancellations (C invoices) | 750 | 391 | -£432k |
| Postage, fees, manual lines | 1,876 | 1,626 | £555k |
| Zero-price stock adjustments | 6,136 | 5,323 | -335,575 units |

The previous document's "median 1 line per invoice" was calculated over all 8,752 invoices and is dominated by the 5,323 zero-price adjustment invoices, which mostly carry a single line reading "check", "damaged", "found", "missing" or nothing at all. Among real sales invoices the median is about 20 lines.

Once the 2,922 sales invoices are merged into 2,691 orders, revenue splits as follows:

| Layer | Orders | Revenue | Share of guest product revenue |
| --- | --- | --- | --- |
| Batch orders (over 50 lines) | 1,044 | £2.49M | 93.2% |
| Shopper-sized orders | 1,647 | £182k | 6.8% |

Sensitivity of the batch cut-off: at 30 lines the batch share is 96%, at 100 lines it is 80%. Whatever threshold is used, the great majority of guest revenue sits in orders no single web shopper places. These orders have a median of 139 to 234 lines and 1 to 2 units per line, which is the signature of a daily consolidated web or marketplace feed booked to one invoice, not a person.

The guest channel P&L, with the identified book alongside:

| Measure | Guest | Identified | Guest share |
| --- | --- | --- | --- |
| Product sales | £2.67M | £17.43M | 13% |
| Returns | -£432k | -£1.10M | 28% |
| Postage recovered | £313k | £151k | 67% |
| Fees, manual, other | £242k | £158k | 61% |
| Net before margin | £2.56M | £16.49M | 13% |
| Invoices | 2,922 | 36,594 | 7% |
| Median unit price | £3.36 | £1.95 | |
| Median line quantity | 1 | 5 | |
| Zero-price or adjustment rows | 6,136 | 71 | 99% |

Two things stand out. The guest channel carries 28% of all returns on 13% of sales, so its return rate is roughly double the trade book. And 99% of all stock adjustments are booked without a customer ID, which means the shrinkage log and the guest channel have been sharing one bucket.

Seasonality and timing of guest demand: Sep to Dec is 54.5% of guest product revenue against 46.7% for trade. Guest revenue is heaviest on Monday (27%) and Tuesday (24%), which is consistent with weekend web orders being processed at the start of the week. The lead-lag test across 1,601 products sold in both channels found the correlation between guest and trade unit growth peaks at lag 0 (0.22) and is near zero at lag +1 (-0.03). Guest demand moves with trade demand, not ahead of it. The leading-indicator idea in the previous document is not supported by the data.

## 2. Pseudo-customers: the linking result

The 1,647 shopper-sized orders link into 1,133 pseudo-customers under the 2-shared-product rule.

| Shared products required | Pseudo-customers | With 2+ orders in a month | Estimated repeat rate | Orders inside repeat groups |
| --- | --- | --- | --- | --- |
| 1 | 580 | 90 | 16% | 70% |
| 2 (used) | 1,133 | 71 | 6% | 36% |
| 3 | 1,280 | 53 | 4% | 26% |

Quote the range 4% to 16%, never the single 6%. The rule links within a month only, so it is a lower bound on true repeat behaviour, and transitive linking can chain unrelated shoppers who bought the same bestsellers, so it is also an upper bound on precision. The largest chain absorbed 58 orders in one month; that group is almost certainly a single trade account ordering through the web without logging in, and it is the reason the "Repeat web wholesaler" cluster exists.

Return attribution worked for 93 of 391 cancellation invoices (24%). Pseudo-customers with an attached return repeat at 38% against 4% for those without, which supports the previous document's view that a return is an engagement signal, not a churn signal.

Side by side (medians, separate tables):

| Measure | Pseudo-customer, all (estimate) | Pseudo-customer, repeat only (estimate) | Identified customer (real) |
| --- | --- | --- | --- |
| Orders | 1 | 3 | 3 |
| Revenue | £12 | £663 | £880 |
| AOV | £12 | £183 | £284 |
| Lines | 2 | 51 | 53 |
| Distinct products | 2 | 45 | 45 |
| Units per line | 1.25 | 1.87 | 9.67 |
| Average unit price | £2.70 | £2.18 | £1.80 |
| Count | 1,133 | 71 | 5,852 |

The typical pseudo-customer is a £12, two-line, single-unit gift purchase. The repeat pseudo-customers look like identified customers in basket width but buy one or two units per line instead of ten. They are shops buying at retail cadence, or consumers buying at wholesale width.

## 3. SOM clusters on the pseudo-customers

Four clusters, named from the component planes (the notebook also keeps the automatic rule-based name for audit).

| Cluster | Customers | Share | Revenue | Share | Revenue per customer | Repeat share | Return rate | Postage line | Median recency (days) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Repeat web wholesaler | 27 | 2% | £103k | 57% | £3,810 | 100% | 1% | 100% | 406 |
| Party-planner basket | 150 | 13% | £61k | 33% | £406 | 18% | 2% | 12% | 286 |
| Single-gift buyer | 928 | 82% | £17k | 9% | £18 | 2% | 0% | 1% | 422 |
| Returner | 28 | 2% | £1k | 1% | £37 | 4% | 94% | 0% | 501 |

Signatures:

| Cluster | Median orders | Median lines | Median AOV | Units per line | Reading |
| --- | --- | --- | --- | --- | --- |
| Repeat web wholesaler | 13 | 386 | £223 | 1.9 | Trade accounts ordering through the web checkout without a login; every one carries a DOTCOM POSTAGE line |
| Party-planner basket | 1 | 15 | £150 | 5.6 | One wide basket of bunting, cakestands and hanging hearts; kitchen and cake is 37% of spend |
| Single-gift buyer | 1 | 2 | £9 | 1.0 | A flag, a jumbo bag, a card; 36% "other" and 18% bags |
| Returner | 1 | 1 | £16 | 1.3 | Christmas and candle lines bought and sent back; 24% Christmas, 27% lights and candles |

Two facts change the strategy. First, 57% of pseudo-customer revenue sits with 27 accounts that behave exactly like the trade book, so the fastest revenue recovery is not marketing, it is getting those 27 to log in. Second, 82% of pseudo-customers are single-gift buyers worth £18 each in total; no segment-level campaign can pay for itself on them and they belong in the automated web funnel only.

Country overlay (absolute counts, the UK is the only stable base):

| Cluster | UK | EIRE | Hong Kong | France | Bahrain | Other |
| --- | --- | --- | --- | --- | --- | --- |
| Repeat web wholesaler | 21 | 6 | 0 | 0 | 0 | 0 |
| Party-planner basket | 101 | 20 | 6 | 6 | 4 | 13 |
| Single-gift buyer | 920 | 4 | 0 | 0 | 1 | 3 |
| Returner | 27 | 0 | 0 | 0 | 1 | 0 |

EIRE stands out again: 26 pseudo-customers carry £30k, more than all 920 UK single-gift buyers together, and 6 of them are repeat web wholesalers. Given that EIRE already has only 3 identified accounts worth £592k, the unlogged Irish web buyers are probably related to those accounts or to the same distributors. Hong Kong (6 pseudo-customers, £9.5k) has no identified presence at all, so the web is its only channel.

## 4. Reference SOM on identified customers, same features

Fitted so that the comparison in section 9 is like for like. Four clusters:

| Cluster | Customers | Share | Revenue | Share | Revenue per customer | Median recency | Median orders | Median AOV | Units per line | Return rate |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Core wholesale | 2,686 | 46% | £12.00M | 69% | £4,469 | 41 | 6 | £341 | 9.6 | 2% |
| Importer / pallet buyer | 512 | 9% | £3.82M | 22% | £7,467 | 59 | 4 | £359 | 11.6 | 3% |
| Lapsed and consumer-like | 2,547 | 44% | £1.11M | 6% | £438 | 318 | 1 | £202 | 9.1 | 1% |
| Returner | 107 | 2% | £494k | 3% | £4,617 | 234 | 2 | £247 | 10.7 | 67% |

The identified map with this feature set splits the base into active core, postage-paying importers, a large lapsed tail and a small returner cell. The 107 returners carry a 67% return rate on £494k of gross sales, which makes them the single most expensive cluster to serve and a clear target for the service work in section 6.

## 5. Management view: every pound accounted for

| Source | Customers | Revenue | Share of total |
| --- | --- | --- | --- |
| Identified: Core wholesale | 2,686 | £12.00M | 60% |
| Identified: Importer / pallet buyer | 512 | £3.82M | 19% |
| Identified: Lapsed and consumer-like | 2,547 | £1.11M | 6% |
| Identified: Returner | 107 | £494k | 2% |
| Guest pseudo: Repeat web wholesaler (estimate) | 27 | £103k | 0.5% |
| Guest pseudo: Party-planner basket (estimate) | 150 | £61k | 0.3% |
| Guest pseudo: Single-gift buyer (estimate) | 928 | £17k | 0.1% |
| Guest pseudo: Returner (estimate) | 28 | £1k | 0.0% |
| Guest batch orders (not shoppers) | n/a | £2.49M | 12% |
| Total product revenue | | £20.11M | 100% |

This is the one slide management needs. Cluster revenue plus pseudo-customer revenue plus batch revenue equals total, and the £2.49M batch line is now visible as its own row instead of being described as "guest shoppers".

## 6. How to increase revenue

Ranked by expected return on effort, using the cluster sizes above.

1. Convert the 27 repeat web wholesalers into logged-in accounts. They are £103k of estimated revenue and behave like core wholesale (13 orders a month, 386 lines, postage on every order). Match them to the trade book by delivery address at the warehouse, not in the data, and give each a trade login with their existing basket history pre-loaded. Expected effect: £100k moves from "estimate" to "known", and they gain access to trade pricing, replenishment reminders and account management, which in the identified base lifts retention to the 64% seen for core wholesale.
2. Bring the batch feed into the customer table. £2.49M, 12% of all product revenue, is booked to 1,044 batch invoices. If the web or marketplace platform holds the order-level customer reference, a one-time export of order ID to invoice ID would let 93% of the guest channel join the SOM as real customers. This is the largest single data fix available and is worth more than every marketing action in this document combined.
3. Sell a second basket to the 150 party-planner buyers. They spend £150 once, 15 lines wide, on bunting, cakestands and hanging hearts, and 18% already buy again within the month. A pre-built "party case" and a 6-week reorder email with their own basket pre-filled is the same playbook the previous document proposed for high-AOV occasional trade buyers, and it is cheaper to run on the web than through account managers.
4. Push the single-gift buyers up, not out. 928 customers at £18 each cannot justify any human touch, but they are 82% of web shoppers and their top items (car flags, jumbo bags, bunting) are add-on lines. Free carriage above a £25 threshold and an attach-item panel built from the "bought with" table in the notebook (Regency Cakestand, paper chain kits and picnic bags are almost never bought alone) is the only lever with a positive return here.
5. Treat EIRE web buyers as an extension of the three EIRE key accounts. 26 pseudo-customers with £30k, including 6 repeat wholesalers, almost certainly belong to the same distributors. Ask the EIRE account manager to reconcile them before Q4.
6. Do not build a guest win-back programme. Median recency across every pseudo-customer cluster is 286 to 501 days. These are one-off buyers who have already gone; the money is in preventing the next cohort from arriving unlogged, which is the checkout fix in the previous document.

## 7. How to improve service

1. Returns are a guest-channel problem first. Guests produce 28% of return value on 13% of sales. The returner cluster is Christmas and candle lines (paper chain kits, scented candles in boxes, seat cushions, cabin bags). Product pages for those lines need better dimension and material information, and fragile lines need packaging review, because the identified returner cluster returns the same categories at a 67% rate.
2. Separate the shrinkage log from the sales system. 5,323 invoices with zero price and no customer are stock checks and damages typed as invoices. Give them a document type of their own. This removes 6,136 rows of noise from every guest-channel report and gives inventory a clean shrinkage series of 335,575 units.
3. Fix the split-invoice behaviour. 231 invoices share a timestamp and country with another invoice. A shopper who receives two invoice numbers for one basket receives two delivery notes and, if anything goes wrong, two return references. One order should be one invoice.
4. Monday and Tuesday processing load. Guest revenue is 51% Monday plus Tuesday. Weekend web orders are being keyed on Monday; either the platform should post them on the day, or dispatch capacity should be weighted to the start of the week so the web customer does not wait three days longer than a trade customer.
5. Give the repeat web wholesalers a trade login before they are asked to buy more. Service first, then revenue.

## 8. Product catalog and inventory from the guest view

The guest top list is the end-consumer signal the previous document asked for, now with the batch feed included and the shopper-sized orders shown separately.

| Product | Guest revenue | Guest orders | Pseudo-customers | Trade revenue | Trade customers |
| --- | --- | --- | --- | --- | --- |
| Regency Cakestand 3 Tier | £58k | 583 | 33 | £286k | 1,314 |
| Party Bunting | £45k | 591 | 29 | £104k | 894 |
| Paper Chain Kit 50's Christmas | £44k | 325 | 10 | £80k | 896 |
| Charlotte Bag Suki Design | £30k | 437 | 17 | £16k | 393 |
| Hot Water Bottle Tea and Sympathy | £27k | 284 | 12 | £36k | 626 |
| Rotating Silver Angels T-Light Holder | £17k | 227 | 8 | £58k | 300 |
| White Skull Hot Water Bottle | £16k | 191 | 5 | £18k | 410 |
| Rabbit Night Light | £16k | 191 | 17 | £51k | 450 |

Lines the public buys that trade under-stocks, by rank gap: Teatime Funky Flower Backpack (guest rank 193, 6 trade customers), Flag of St George Car Flag, Retro Bar Stools in black and red, Blue Savannah Picnic Hamper, Kensington Coffee Set (guest rank 21, trade rank far lower). These belong in the trade catalogue's recommendation panel because the end-consumer demand is proven.

Category mix: guests over-index on Christmas (1.65x trade share), bags (1.35x) and kitchen and cake (1.10x), and under-index on lights and candles (0.74x) and decor and signs (0.80x). For the tiering in section 7 of the previous document, this moves hot water bottles, Charlotte bags and paper chain kits from tier C swing into tier B seasonal hero, because the consumer demand is concentrated in Q4 and is not visible in the trade book.

Basket clustering of the 1,647 shopper orders found two revenue-bearing basket types, a 19-line kitchen-heavy basket without postage (285 orders, £83k) and a 25-line kitchen basket with postage (289 orders, £78k), which between them are 88% of shopper revenue. The six remaining types are 1 to 3 line gift baskets under £13. Two web assortment cases, one with delivery and one for collection, would cover the baskets that matter.

## 9. Comparison with the previous document: what changed because of pseudo-customers

The previous document (24 Sep 2026) treated the unattributed rows as a single "guest / direct-to-consumer" channel and drew six conclusions about it. This is how each one stands after the salvage.

| Previous claim | Status | What the pseudo-customer work found |
| --- | --- | --- |
| Guest channel is £3.23M, 15.4% of gross sales | Revised down | Guest product sales are £2.67M (13%). The £3.23M included £313k of postage and £242k of fees and manual lines, which are not merchandise |
| Guest invoices are single-line, single-unit retail baskets (median 1 line) | Wrong | The median of 1 came from 5,323 zero-price adjustment invoices. Real guest sales invoices have a median of about 20 lines, and 93% of guest revenue sits in batch orders of 139 to 1,348 lines |
| Missing ID marks a different customer type, retail shoppers | Partly right | True for 928 single-gift buyers, who are 82% of pseudo-customers but 0.1% of total revenue. Wrong for the money: the repeat web wholesaler cluster and the batch feed behave like trade accounts that never logged in |
| Guest demand is a leading indicator for trade re-orders | Not supported | Correlation of monthly unit growth peaks at lag 0 (0.22) and is -0.03 at lag +1 across 1,601 shared products. Guest and trade move together |
| Guest revenue is 54.5% Sep to Dec and heavier on Monday and Tuesday | Confirmed | 54.5% Q4, 27% Monday, 24% Tuesday, identical figures |
| Pseudo-customer matching should be used only to estimate the web repeat rate | Done, and it gave more | Estimated within-month repeat rate is 4% to 16% depending on the overlap rule. But the linking also isolated 27 accounts worth £103k that are almost certainly existing trade customers, which is an actionable list, not just a rate |
| Capturing an email at checkout would move about £1.5M a year into the identified base | Revised | The fix is bigger and simpler: the £2.49M batch feed almost certainly already has order-level customer references on the web platform. Matching invoice to platform order ID recovers 93% of the channel without changing checkout |
| Zero-price rows are samples and damaged stock | Confirmed and quantified | 6,136 rows, 5,323 invoices, 335,575 units, 99% of all adjustments in the file, with free-text reasons "check", "damaged", "found", "missing" |

How the SOM picture changed:

| Aspect | Previous document | Now |
| --- | --- | --- |
| Customers in scope | 5,852 identified only; £3.2M reported as one "guest" line | 5,852 identified in one map, 1,133 pseudo-customers in a second map, £2.49M batch shown as its own line. Total £20.11M accounted for row by row |
| Expected identified clusters | Six named in advance (core wholesale, importer, seasonal stockist, high-AOV occasional, consumer-like, lapsed) | Four found by silhouette with the shared feature set: core wholesale 69% of revenue, importer 22%, lapsed and consumer-like 6%, returner 3%. Seasonal stockists and high-AOV occasional buyers did not separate on this feature set; they sit inside core wholesale and lapsed. The EDA.ipynb map with 8 features and a fixed k of 5 found a similar shape |
| Returners | A feature, not a cluster | A cluster in both maps: 107 identified accounts at a 67% return rate on £494k, and 28 pseudo-customers at 94%. Service action in section 7 follows directly |
| Guest channel segments | None; one channel | Four: repeat web wholesaler (57% of pseudo revenue on 27 accounts), party-planner basket (33%), single-gift buyer (9%), returner (1%) |
| Country reading | UK dominates; EIRE is 3 key accounts | Unchanged for the trade book. New: 26 EIRE pseudo-customers with £30k that should be reconciled to the 3 key accounts, and Hong Kong exists only on the web |
| Highest-value action | Segment-driven retention on core wholesale | Unchanged for the trade book. For the guest channel the highest-value action moved from marketing to data reconciliation: log in the 27 wholesalers, match the batch feed |

What did not change: the trade book conclusions of the previous document stand. Core wholesale funds the year, importers are concentrated risk, the catalogue tail should be cut, and churn must be defined against each customer's own cadence and the Q4 season. The pseudo-customer work adds a fourth cluster (returners) to act on, removes one idea (guest demand as a leading indicator) and replaces the "capture an email" fix with a larger and cheaper one.

Limits to keep in the footnotes: the linking rule is within-month only; the batch threshold of 50 lines is an analyst assumption with sensitivity reported; cluster names were assigned by reading the component planes and should be re-checked after any refit; and nothing in the pseudo-customer tables should be joined to a real Customer ID until the warehouse or the web platform confirms the match.
