# Master Explainer: Customer Segmentation of a Gift Wholesaler with Self-Organizing Maps

Purpose: give every teammate the full story behind the 12-slide deck (`NN_NotEditable.pptx`) so anyone can present any slide and answer questions on it. It walks slide by slide, and for each slide it covers what is shown, why we did it, how it was computed, and what we assumed, both technically and in business terms.

Source files, all in Downloads:

| File | What it is |
| --- | --- |
| `retail.csv` | The raw data, 1,067,371 rows |
| `EDA.ipynb` | Original exploratory notebook plus the first SOM on identified customers (5 clusters, 8 features) |
| `Guest_Pseudo_Customers.ipynb` | Salvage of the rows with no Customer ID, pseudo-customer linking, five channel analyses |
| `Guest_Pseudo_Customer_SOM.ipynb` | SOM on pseudo-customers and a like-for-like reference SOM on identified customers |
| `Gift_Shop_SOM_Summary.md` | First write-up (24 Sep 2026), identified customers and strategy |
| `Gift_Shop_Guest_Channel_SOM_Summary.md` | Second write-up (25 Sep 2026), guest channel, pseudo-customers, comparison |
| `Claude_Design_Prompt_Gift_Shop_SOM_Deck.md` | The brief the deck was built from |

## 0. Problem statement and the dataset

**The business.** A UK-based online giftware company that sells mostly to wholesale trade accounts (gift shops, distributors) and also to end consumers through its website and marketplaces. Management wants to know who its customers are, which ones are worth protecting, which are worth growing, and where revenue is at risk.

**The question we were asked.** Segment customers by purchase behaviour so that marketing, account management, inventory and country teams can each act on a small number of named groups instead of 6,000 individual accounts.

**The dataset.** This is the public Online Retail II dataset (UCI), one row per invoice line.

| Column | Meaning | Notes |
| --- | --- | --- |
| Invoice | Invoice number | Starts with "C" for a cancellation |
| StockCode | Product code | Five digits plus optional letter for real products; text codes for postage, fees, adjustments |
| Description | Product name | Free text, 0.4% missing, mixed case |
| Quantity | Units on the line | Negative on cancellations and stock corrections |
| InvoiceDate | Timestamp to the second | 1 Dec 2009 to 9 Dec 2011 |
| Price | Unit price in GBP | Zero on samples and adjustments |
| Customer ID | Trade account number | Missing on 22.8% of rows |
| Country | Customer's country | 43 values |

Key sizes: 1,067,371 rows, 53,628 invoices, 5,942 identified customers, 43 countries, 24 months plus 9 days. There is no margin, no cost, no postcode and no email in the file.

**Why this dataset fits the question.** It is transaction-level, spans two full years so seasonality can be seen twice, has a customer key for most rows, and mixes wholesale and retail behaviour, which is exactly the situation where a one-size customer strategy fails.

**Definitions used everywhere.**

- Revenue = Quantity x Price at line level. Gross merchandise sales exclude cancellations, zero-price rows and non-product codes.
- A product line is a StockCode matching `^\d{5}`. Everything else (POST, DOT, M, S, BANK CHARGES, AMAZONFEE, gift_ codes) is a fee, service or adjustment.
- Q4 or peak season = September to December.
- Identified customer = row with a Customer ID. Guest or unattributed = row without one.

## Slide 1. Title

Nothing to present beyond the framing sentence: "We segmented the customer base with a Self-Organizing Map, found that a fifth of the data had no customer key, salvaged what we could from it, and it changed the answer."

## Slide 2. The data at a glance (EDA)

**What is shown.** Four stat tiles (1,067,371 lines, 5,942 identified customers, 53,628 invoices, 24 months) and a missing-value bar: Customer ID 22.8%, Description 0.4%, all other columns 0%.

**Why we start here.** Every later number depends on cleaning choices, and the missing Customer ID is the single fact that shapes the whole project. The audience needs to see it before the model.

**How it was computed.** `df.isna().mean()` per column in `EDA.ipynb`. Exact duplicates were counted (34,335) but not dropped, because many are genuine repeat lines within one invoice.

**Technical assumptions.**

- Customer ID is cast to string. Treating it as a number in correlations or outlier tables produces meaningless output, which the original EDA did.
- InvoiceDate is parsed on load. The original EDA never parsed it, so no recency or seasonality features were possible until this was fixed.
- Cancellations (19,494 rows, 8,292 invoices, -£1.53M) are separated, not netted against sales.

**Business assumptions.** A missing Customer ID is not a random data-entry gap. We will show on slide 7 that it marks a different sales channel.

## Slide 3. Seasonality

**What is shown.** Monthly revenue Dec 2009 to Dec 2011 with the Sep to Dec windows shaded. Callouts: Nov 2010 and Nov 2011 both above £1.14M, February trough at 5.4% of the year. Sep to Dec is 47% of annual revenue.

**Why it matters.** Any churn rule that ignores the season will call most customers lost every February. Any inventory rule that uses one seasonality index will over-stock evergreen lines and under-stock Christmas lines. Seasonality is the structural fact that every strategic recommendation later has to respect.

**How it was computed.** Line revenue resampled to calendar months on the cleaned identified table; calendar-month shares averaged across the two years.

**Assumptions.** The two years are treated as representative. December 2011 is only 9 days, so it is excluded from any year-on-year comparison.

## Slide 4. Why segment

**What is shown.** Top 20% of customers produce 77% of revenue. 27.6% of customers bought once and contribute 3.2% of revenue.

**Why it matters.** With this level of concentration, a single playbook wastes money on the tail and under-serves the head. Segmentation is the tool that tells you which customers get an account manager, which get an automated email, and which get nothing.

**How it was computed.** Customers ranked by total gross merchandise sales; cumulative revenue share at the 20th percentile. One-time buyers counted as customers with exactly one invoice.

**Assumptions.** Revenue is the value measure because margin is not in the file. A customer with a high return rate will look more valuable than they are; return rate is added as a feature later to correct for this.

## Slide 5. Why a Self-Organizing Map

**What is shown.** A three-step flow (customer features, 2-D grid of neurons, named segments) and a method comparison where only SOM gets a tick.

**What a SOM is, in one paragraph.** A grid of neurons, each holding a weight vector in the same feature space as the customers. Training repeatedly picks a customer, finds the closest neuron (the best matching unit), and pulls that neuron and its grid neighbours toward the customer. After training, neighbouring neurons hold similar customers, so the grid is a 2-D map of the customer base where distance on the grid means behavioural similarity. Clusters are read off the map afterwards; the number of clusters is not fixed in advance.

**Why SOM and not the alternatives.**

| Method | Why it is weaker for this data |
| --- | --- |
| K-Means | Assumes round, equal-size clusters. Our base is a long tail with a few £100k+ accounts that pull centroids. k must be fixed up front |
| Hierarchical | Works on 5,852 rows, but there is no natural way to look at 11 features at once, and the dendrogram cut is arbitrary |
| DBSCAN / HDBSCAN | RFM-style features put most customers in one dense blob, so it returns one cluster plus noise |
| Gaussian mixture | Same shape assumptions as K-Means plus a Gaussian one that log-transformed spend still violates |
| Autoencoder | 5,852 rows is too few to train a deep model reliably; results vary run to run and are hard to explain to management |
| Supervised models | Need a label. There is no churn or value label in the data |

What SOM gives that the others do not, all at once: topology (a customer drifting from a loyal cell toward a lapsing cell can be tracked quarter to quarter), component planes (one heat-map per feature on the same grid, so management sees where high AOV coincides with low frequency), an outlier corner (extreme accounts occupy one region instead of distorting every cluster), and no k up front.

**Technical assumptions.** Standard-scaled inputs, log transform on skewed features so that a £600k account does not dominate the distance calculation, Gaussian neighbourhood, random-order training. Cluster count is chosen afterwards by K-Means on the neuron weights with silhouette.

## Slide 6. SOM results on identified customers only

**What is shown.** Four clusters on 5,852 identified customers with revenue share: Core wholesale 69%, Importer / pallet buyer 22%, Lapsed and consumer-like 6%, Returner 3%. Footer: quantisation error 1.00, topographic error 0.21.

**Which SOM this is.** The deck uses the reference SOM from `Guest_Pseudo_Customer_SOM.ipynb`, not the first SOM in `EDA.ipynb`. The reason is comparability: slide 12 compares maps with and without pseudo-customers, and that is only fair if both maps use the same 11 features and the same settings. The `EDA.ipynb` map (8 features, fixed k = 5) found a similar shape and is still valid as the original exploratory result; if asked, say the two agree on the core, importer and lapsed groups.

**Feature set (11 per customer).** Recency (days since last order to 10 Dec 2011), orders, revenue, average order value, lines, distinct products, average units per line, average unit price, Q4 share of spend, return rate (cancelled value / gross value), postage flag (ever paid a POST, DOT or C2 line). Seven of these are log-transformed.

**Settings.** 20x20 grid (side is about sqrt(5 x sqrt(N))), sigma 1.5, learning rate 0.5, Gaussian neighbourhood, PCA initialisation, 10,000 random iterations, seed 42. Codebook clustered with K-Means over k = 3 to 7; silhouette peaked at k = 4.

**Reading the clusters.**

| Cluster | Customers | Median recency | Median orders | Median AOV | Units per line | Return rate | Reading |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Core wholesale | 2,686 | 41 days | 6 | £341 | 9.6 | 2% | The engine; active, monthly cadence, funds the off-season |
| Importer / pallet buyer | 512 | 59 days | 4 | £359 | 11.6 | 3% | Every one pays postage; large, rarer orders; mostly non-UK |
| Lapsed and consumer-like | 2,547 | 318 days | 1 | £202 | 9.1 | 1% | Bought once, long ago |
| Returner | 107 | 234 days | 2 | £247 | 10.7 | 67% | Two-thirds of what they buy comes back |

**Map quality.** Topographic error under 0.25 means neighbouring cells can be trusted as similar. Quantisation error of 1.00 on standardised data is acceptable for 11 features on 5,852 rows.

**Business assumptions.** Cluster names were assigned by reading the component planes (which features are extreme where), never by grid position. The seasonal-stockist and high-AOV-occasional groups predicted in the first write-up did not separate on this feature set; they sit inside core wholesale and lapsed. Say this if asked, it is not a failure, it is what the data supports.

## Slide 7. Why the missing Customer ID matters

**What is shown.** A donut of gross product revenue: identified £17.43M, unattributed £2.67M (13%). Callouts: the unattributed rows carry 28% of all returns, 67% of all postage lines, 99% of all stock adjustments.

**Why we did not just drop the rows.** 243,007 rows is too much revenue to ignore, and the profile of those rows is different from the trade book: higher median unit price (£3.36 vs £1.95), single-unit lines, DOTCOM POSTAGE and Amazon fee lines. That is the signature of the web and marketplace channel, where the buyer is not a registered trade account. The missing ID is informative.

**Why we did not impute.** A row with no key cannot carry recency or frequency. Assigning IDs by country and date would invent customers and contaminate the SOM. So the rule is: exclude from the customer SOM, keep as a separate channel, report it alongside the clusters so management sees cluster revenue plus guest revenue equals total.

**How it was computed.** Every row classified once into product, cancellation, postage, fee or manual, zero-price adjustment. Shares are the guest row count or value divided by the total in each class.

**Business assumption.** The guest channel is treated as a channel with its own P&L, not as a data-quality failure to be fixed in the model. The fix belongs in the business (checkout and platform reconciliation, slide 12).

## Slide 8. Rules for building pseudo-customers

**What is shown.** A five-step cycle around "invoice": merge split invoices, flag batch orders, link within one calendar month, require 2 shared products, attach returns within 60 days.

**Why we built pseudo-customers at all.** The guest channel has no customer key, but each invoice still has a timestamp, a country and a basket. If two invoices in the same country and month share products, they are probably the same shopper. Grouping them gives an estimate of repeat behaviour on the web channel and a table that can be segmented, as long as it is clearly labelled as an estimate and never joined to real IDs.

**The decisions that were made by the analyst and the ones that were assumed.** The analyst decided: link invoices into probable repeat shoppers (rather than only basket-level analysis); "repeat" means a second purchase within the same calendar month; pseudo-customers stay separate from identified customers; returns are a feature; very large invoices are batch orders. Everything else was assumed and is a parameter in the notebook.

| Rule | Value | Technical reasoning | Business reasoning |
| --- | --- | --- | --- |
| Merge split invoices | Same timestamp to the second, same country | 231 invoices share a timestamp with another | Nobody places two web orders in the same second; the platform split one order across invoice numbers |
| Batch flag | More than 50 product lines | Identified customers have a median of 12 lines; guest 90th percentile is 234, 99th is 581 | A 400-line invoice with one unit per line is a daily consolidated feed, not a person |
| Link window | Same country, same calendar month | Country and month are the only hard keys in the row | Matches the analyst's definition of a repeat |
| Overlap threshold | At least 2 shared stock codes | 1 shared code links anyone who bought the bestseller; 2 is the minimum that is not coincidence | Sensitivity reported at 1, 2 and 3 |
| Linking is transitive | Union-find (connected components) | Standard entity resolution | A chain of A to B to C is one shopper |
| Return attribution | Most recent order in the same country within 60 days that shares a product | Deterministic, one return to one pseudo-customer | Typical UK giftware return window is 28 to 60 days |

**How linking is computed.** Per country-month, a sparse order-by-product matrix M is built; M times M-transpose gives shared product counts between every pair of orders; pairs at or above the threshold become edges; connected components are the pseudo-customers. It runs in seconds on 1,647 orders.

**What pseudo-customers are not.** They are never given a real Customer ID, never mixed into the identified SOM, and every figure derived from them carries an ESTIMATE tag.

## Slide 9. What the salvage actually found

**What is shown.** 8,752 unattributed invoices, minus 5,323 zero-price adjustments, minus 391 cancellations, equals 2,922 sales invoices. Those 2,922 merge into 2,691 orders, of which 1,044 batch orders hold £2.49M (93%) and 1,647 shopper-sized orders hold £0.18M (7%). The 1,647 orders link into 1,133 pseudo-customers.

**Why this is the most important slide in the deck.** The first write-up described the guest channel as single-line, single-unit retail baskets with a median of 1 line per invoice. That median was computed over all 8,752 invoices and was dominated by the 5,323 zero-price adjustment invoices, which mostly carry one line reading "check", "damaged", "found", "missing" or nothing at all. Real guest sales invoices have a median of about 20 lines. The "guest retail channel" is mostly a consolidated web or marketplace feed booked to one invoice a day.

**Sensitivity.** At a 30-line batch threshold the batch share is 96%; at 100 lines it is 80%. The conclusion does not depend on the cut-off.

**Business implication.** The biggest lever on the guest channel is not marketing to shoppers; it is reconciling the batch feed with the web platform's own order records, which almost certainly hold a customer reference per order. That would move £2.49M into the identified base without changing checkout.

## Slide 10. SOM on pseudo-customers and what each cluster means

**What is shown.** Four clusters on 1,133 pseudo-customers, node size proportional to revenue.

| Cluster | Customers | Revenue share | Median orders | Median lines | Median AOV | Postage line | Return rate | Reading |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Repeat web wholesaler | 27 | 57% | 13 | 386 | £223 | 100% | 1% | Trade accounts ordering through the web checkout without logging in |
| Party-planner basket | 150 | 33% | 1 | 15 | £150 | 12% | 2% | One wide basket of bunting, cakestands and hanging hearts; kitchen and cake 37% of spend |
| Single-gift buyer | 928 | 9% | 1 | 2 | £9 | 1% | 0% | A flag, a jumbo bag, a card |
| Returner | 28 | 1% | 1 | 1 | £16 | 0% | 94% | Christmas and candle lines bought and sent back |

**Settings.** Same 11 features and same training settings as slide 6. 13x13 grid for 1,133 rows. Quantisation error 0.754, topographic error 0.147. Silhouette peaked at k = 4 (0.378).

**Two facts that change the strategy.** 57% of pseudo-customer revenue sits with 27 accounts that behave exactly like the trade book, so the fastest recovery is getting them to log in, not marketing. 82% of pseudo-customers are single-gift buyers worth £18 each in total, so no segment-level campaign can pay for itself on them.

**Repeat-rate estimate.** 6% of pseudo-customers placed 2 or more orders in a month under the 2-shared-product rule; 16% under 1 shared product; 4% under 3. Always quote the range. The rule links within a month only, so it is a lower bound on true repeat behaviour, and transitive chaining can merge unrelated shoppers who bought the same bestsellers, so it is also an upper bound on precision. The largest chain absorbed 58 orders in one month and is almost certainly one trade account.

**Returns as a feature.** 93 of 391 cancellation invoices were attached to a pseudo-customer. Pseudo-customers with an attached return repeat at 38% versus 4% without, which supports treating a return as an engagement signal rather than a churn signal.

## Slide 11. Strategic decisions by cluster and country

**What is shown.** A 2x2 of revenue per customer against retention potential with all eight clusters placed, one action each, and a country strip.

**Actions and why.**

| Cluster | Action | Reasoning |
| --- | --- | --- |
| Core wholesale (identified) | Protect with account managers, replenishment reminders at each customer's own cadence | 69% of revenue, monthly cadence, 64% year-on-year retention; highest lifetime value per pound of service cost |
| Importer / pallet buyer (identified) | Forward-order contracts before Q4 | 22% of revenue on 512 accounts; concentrated risk, one loss moves total revenue by 1% to 3% |
| Lapsed and consumer-like (identified) | One automated win-back before Q4, then drop from active lists | 44% of customers, 6% of revenue; win-back rates in giftware are low |
| Returner (identified) | Fix packaging and product pages for the returned categories | 67% return rate on £494k; the most expensive cluster to serve |
| Repeat web wholesaler (pseudo) | Give them a trade login, matched by delivery address at the warehouse | £103k behaving like core wholesale; logging in unlocks trade pricing and retention tools |
| Party-planner basket (pseudo) | Reorder email at 6 weeks with their own basket pre-filled, pre-built party case | 18% already reorder within the month; cheap to run on the web |
| Single-gift buyer (pseudo) | Free carriage above £25, attach-item panel | Only lever with positive return on £18 customers |
| Web returner (pseudo) | No spend; feed the product list into the packaging fix | 28 customers, £1k |

**Country reading.** The UK is 91% of customers and the only base large enough to act by segment. EIRE has 3 identified key accounts worth £592k plus 26 web pseudo-customers worth £30k, 6 of them repeat web wholesalers; reconcile them to the key accounts before Q4. Hong Kong has no identified presence at all; 6 web buyers, £9.5k, web is its only channel. For every non-UK country quote absolute counts, not percentages, because the bases are too small for stable shares.

**Business assumptions.** Retention potential is judged from median recency and repeat share, not from a fitted churn model, because there is no churn label in the data. Profitability is approximated by revenue minus returns because margin is not in the file.

## Slide 12. With and without pseudo-customers, and why the numbers were wrong

**What is shown.** Before: one £20.97M donut with a single green guest wedge and the caption "single-line retail baskets, median 1 line". After: a £20.11M product-revenue donut with nine wedges (four identified clusters, four pseudo clusters, one batch wedge) and the caption "median 20 lines, 93% batch feed". Three arrows: guest revenue £3.23M to £2.67M; leading-indicator idea not supported; fix moved from email capture to matching the batch feed.

**Why the totals differ.** £20.97M was gross sales including postage, fees and manual lines. £20.11M is product revenue only, after every row is classified once. The difference is not lost money; it is money that was previously counted as merchandise.

**What changed and what did not.**

| Claim in the first write-up | Status | What changed it |
| --- | --- | --- |
| Guest channel is £3.23M, 15.4% of sales | Revised to £2.67M, 13% | £313k postage and £242k fees were counted as merchandise |
| Guest invoices are single-line retail baskets | Wrong | Median of 1 came from 5,323 adjustment invoices; real median is about 20; 93% is batch feed |
| Missing ID marks retail shoppers | Partly right | True for 928 single-gift buyers (0.1% of revenue); wrong for the money, which behaves like trade |
| Guest demand leads trade demand by a month | Not supported | Across 1,601 shared products, correlation of monthly unit growth is 0.22 at lag 0 and -0.03 at lag +1 |
| Guest revenue is 54.5% Sep to Dec, heavy on Monday and Tuesday | Confirmed | Identical figures |
| Capture an email at checkout to recover about £1.5M a year | Revised | Matching the £2.49M batch feed to platform order references is bigger and needs no checkout change |
| Zero-price rows are samples and damaged stock | Confirmed and quantified | 6,136 rows, 5,323 invoices, 335,575 units, 99% of all adjustments in the file |

The trade-book conclusions (protect core wholesale, contract the importers, cut the catalogue tail, define churn against each customer's own cadence and the Q4 season) are unchanged. The pseudo-customer work added a returner cluster to act on, removed the leading-indicator idea, and replaced the checkout fix with a larger and cheaper one.

**The three decisions that were being made on wrong numbers (bottom strip).**

- Revenue: the guest channel was overstated by £0.56M of postage and fees, and its shape was described as retail when it is mostly a feed.
- Inventory: 335,575 units of shrinkage were sitting inside the sales system as zero-price invoices, so shrinkage and guest sales shared one bucket and neither could be trusted.
- Demand: Q4 stocking rules were built on a single-gift basket profile that does not exist at scale; the real guest demand arrives as wide consolidated orders.

**The root cause in one sentence.** The web and marketplace platform books orders without passing the customer reference into the invoicing system, and stock corrections are typed as invoices, so a fifth of the file has no key and a channel that does not exist was analysed in its place.

## Appendix A. Technical assumptions in one place

| Area | Assumption |
| --- | --- |
| Cleaning | Product = StockCode matching `^\d{5}`; cancellation = Invoice starting with C; zero price = adjustment; StockCode upper-cased (raw file mixes 85123a and 85123A) |
| Duplicates | Kept; exact duplicate rows are mostly genuine repeat lines within one invoice |
| Missing Description | Filled from the modal description of the same StockCode; all filled |
| Revenue | Quantity x Price at line level; gross merchandise sales exclude cancellations, zero-price and non-product codes |
| Features | 11 per customer, 7 log-transformed (orders, revenue, AOV, lines, distinct products, units per line, average price), all standard-scaled |
| SOM | MiniSom, Gaussian neighbourhood, sigma 1.5, learning rate 0.5, PCA init, 10,000 random iterations, seed 42, grid side about sqrt(5 x sqrt(N)) |
| Cluster count | K-Means on the codebook, k from 3 to 7, silhouette on the neuron weights; customers inherit their best matching unit's cluster |
| Cluster names | Assigned by reading component planes and cluster medians; an automatic rule-based name is kept in the export for audit |
| Pseudo-customer linking | Same country, same calendar month, at least 2 shared stock codes, transitive; sensitivity at 1, 2, 3 |
| Batch threshold | 50 product lines; sensitivity at 30, 50, 100 |
| Return attribution | Most recent same-country order within 60 days sharing at least one product |
| Basket clustering (notebook only) | K-Means on log-scaled order features, k by silhouette, shopper-sized orders only |
| Lead-lag test | Log month-over-month unit growth per product, 1,601 products active 12+ months in both channels, correlation at lags -1 to +2 |

## Appendix B. Business assumptions in one place

| Area | Assumption |
| --- | --- |
| Value | Revenue stands in for value because margin is not in the file; return rate corrects the worst distortion |
| Channel | Missing Customer ID marks the web and marketplace channel, not random data loss |
| Batch orders | Orders over 50 lines are consolidated platform feeds, not individual shoppers |
| Repeat | A second purchase within the same calendar month, per the analyst's decision |
| Returns | An engagement signal; kept as a feature, not used to exclude customers |
| Season | Sep to Dec is the peak; churn and stocking rules must be relative to it |
| Country | Only the UK is large enough for percentage-based segment actions; other countries get absolute counts and account-level handling |
| Pseudo-customers | Estimates, never assigned real IDs, never mixed into the identified SOM, always tagged ESTIMATE |
| Root-cause fix | Belongs in the platform integration and the stock-correction process, not in the model |

## Appendix C. Numbers most likely to be asked about

| Question | Answer |
| --- | --- |
| How many customers are in the SOM | 5,852 identified after cleaning (5,942 before) |
| How many pseudo-customers | 1,133 from 1,647 shopper-sized orders |
| Guest revenue | £2.67M product; £2.49M of it in 1,044 batch orders |
| Repeat rate on the web | 4% to 16% depending on the overlap rule; 6% at the rule used |
| Top 20% of customers | 77% of revenue |
| Q4 share | 47% trade, 54.5% guest |
| Year-on-year retention | 64% of year-one customers bought in year two; 51% of Q4-2010 buyers returned in Q4-2011 |
| Largest identified cluster | Core wholesale, 2,686 customers, £12.0M, 69% |
| Most expensive cluster to serve | Identified returners, 107 customers, 67% return rate on £494k |
| Map quality | Topographic error 0.21 identified, 0.15 pseudo; both under the 0.25 threshold |
