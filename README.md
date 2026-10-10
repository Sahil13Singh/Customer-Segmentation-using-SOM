# Master Explainer: Customer Segmentation of a Gift Wholesaler with Pseudo-Customers and Self-Organizing Maps

**Companion to `Final.pptx` (12 slides).** As of 9 Oct 2026.

`Who Are Our Customers v2.pptx` is the same deck in editable form. Its slide text was checked line by line against this document, and every number matches.

**Purpose.** This document lets any teammate present any slide and defend every number, method and recommendation in front of business and technical reviewers.

**Contents**
1. The problem and the data
2. Slide-by-slide walkthrough of `Final.pptx`
3. Pseudo-customers: the deterministic rules (concept, maths, code)
4. Why deterministic rules, and not an ML model or DBSCAN / HDBSCAN
5. DBSCAN and HDBSCAN explained (concept, maths, code, results)
6. The Self-Organizing Map explained (concept, maths, code)
7. From neurons to segments: K-Means on the codebook, silhouette, QE and TE
8. Code base map and libraries
9. Business: intrinsic assumptions, industry practice, limitations
10. Likely questions and answers

Appendix A lists the numbers reviewers ask about most.

**Source files**, all in `Downloads/Explainer (1)/`

| File | Role |
|---|---|
| `retail.xlsx` | Raw data (see the data note in section 1) |
| `EDA.ipynb` | Exploratory analysis and the first SOM: identified customers, 8 features, fixed k = 5 |
| `Guest_Pseudo_Customers.ipynb` | Builds pseudo-customers from the no-ID rows (deterministic linking). Its exported CSVs feed the SOM notebook |
| `Guest_Pseudo_Customer_SOM.ipynb` | SOM on pseudo-customers, plus a like-for-like reference SOM on identified customers |
| `Guest_Pseudo_Customers_DBSCAN_HDBSCAN.ipynb` | The density-clustering alternative, tested against ground truth |
| `Gift_Shop_SOM_Master_Explainer.md`, `Gift_Shop_Guest_Channel_SOM_Summary.md` | Earlier write-ups. All figures in this document agree with them |
| `Final.pptx` | The deck this document explains |

**Labelling rule used throughout.** Every figure derived from pseudo-customers is an **ESTIMATE**. There are three populations, and they are never added together:
- **Identified customers:** real accounts.
- **Pseudo-customers:** estimated shoppers.
- **Batch orders:** consolidated feeds, not people.

---

## 1. The problem and the data

### 1.1 Business context

The company is a UK-based online giftware wholesaler. It sells home decor, kitchen and cake accessories, Christmas lines, bags and novelty gifts. Most sales go to trade accounts (gift shops and distributors). Some go to end consumers through the website and marketplaces.

Management's question was: **who are our customers?** Specifically, they need to tell apart:
- valuable trade accounts;
- occasional buyers;
- anonymous web shoppers;
- costly returners.

They want a small number of named groups that marketing, account management, inventory and country teams can each act on.

### 1.2 Dataset

This is the public **Online Retail II** dataset (UCI). Each row is one invoice line.

| Column | Meaning | Notes |
|---|---|---|
| Invoice | Invoice number | A leading "C" marks a cancellation |
| StockCode | Product code | Five digits plus an optional letter for products. Text codes are postage, fees or adjustments |
| Description | Product name | 0.4% missing |
| Quantity | Units | Negative on cancellations and stock corrections |
| InvoiceDate | Timestamp to the second | 1 Dec 2009 to 9 Dec 2011 |
| Price | Unit price in GBP | Zero on samples and adjustments |
| Customer ID | Trade account | **22.8% missing** |
| Country | Customer country | 43 values |

**Headline sizes:** 1,067,371 rows · 53,628 invoices · 5,942 identified customers (5,852 after cleaning) · 43 countries.

**Fields that do not exist:** margin, cost, postcode and email. Every "value" measure is therefore revenue-based.

> **Data note.** `retail.xlsx` holds 1,048,575 rows, which is Excel's row limit. It ends on 4 Dec 2011, so about 18.8k rows (5–9 Dec 2011) are missing from it.
> - The deck's figures come from the full 1,067,371-row file used in the earlier notebooks.
> - The DBSCAN/HDBSCAN notebook runs on the xlsx, so its counts are about 1% lower. For example, it finds 1,632 shopper-sized orders, not 1,647.
> - The overlap rule was re-run on the same xlsx data inside that notebook, so the method comparison is like for like.

### 1.3 Cleaning and definitions (used in every notebook)

- **Product line:** `StockCode` matches the regex `^\d{5}`. Everything else (POST, DOT, M, BANK CHARGES, AMAZONFEE, gift_ codes) is a fee, service or adjustment.
- **StockCode case:** upper-cased, because the raw file mixes `85123a` and `85123A`.
- **Cancellation:** `Invoice` starts with `C`. There are 19,494 rows, 8,292 invoices and −£1.53M. These are **kept separate**, not netted against sales.
- **Zero-price row:** a stock adjustment or sample, not a sale.
- **Revenue:** `Quantity × Price` at line level. Product revenue excludes cancellations, zero-price lines and non-product codes.
- **Customer ID:** cast to **text**. As a number it produces meaningless correlations.
- **Duplicates:** the 34,335 exact duplicates are kept, because most are genuine repeat lines within an invoice.
- **Q4 / peak:** September to December. Dec 2011 has only 9 days, so it is excluded from year-on-year comparisons.

---

## 2. Slide-by-slide walkthrough of `Final.pptx`

The deck runs in five acts: **data (2–3) → problem (4) → solution (5–6) → method (7–8) → results and action (9–12).**

### Slide 1: Who Are Our Customers?

The opening visual shows the journey: transactions become a map, and the map becomes eight segments.
- Four segments are **identified**, from the trade book.
- Four are **estimated**, from anonymous web orders.

Say this up front: the two groups are never added together.

### Slide 2: 1.07 million lines. One critical blind spot.

**Shown:** stat tiles for 1,067,371 lines, 53,628 invoices, 5,942 customers and 43 countries, plus a completeness bar. Customer ID is 22.8% missing; Description is 0.4% missing.

**Why it matters:** the missing Customer ID is the single fact that shapes the whole project. 5,942 customers are in the raw file, and 5,852 enter the model after cleaning.

**How it was computed:** `df.isna().mean()` per column.

**Business context on the slide:**
- The UK is about 91% of identified customers.
- The missing IDs carry £2.67M of product revenue.
- Product margins are unavailable.

### Slide 3: Demand is seasonal, concentrated, and easy to misread.

**Seasonality (identified customers):**
- Sep–Dec is about 47% (46.7%) of annual revenue.
- Nov 2010 and Nov 2011 each exceed £1.14M.
- February is the trough, at 5.4%.
- The guest channel peaks harder, at 54.5% in Sep–Dec.

**Concentration:**
- The top 20% of customers bring 77% of revenue.
- 27.6% of customers bought only once, and they bring 3.2% of revenue.

**Implication:**
- A quiet February is the calendar, not churn.
- Retention rules and stock plans must be season-aware.
- A single playbook wastes money on the tail and under-serves the head.

**Computation:** line revenue resampled to calendar months. Shares are averaged across the two years. The chart shape is conceptual; the callout values are real.

### Slide 4: Missing Customer IDs concealed a second commercial story.

Product revenue of £20.11M splits into **identified £17.43M** and **unattributed £2.67M (13%)**. The unattributed rows also carry:
- **28% of all returns**;
- **67% of all postage lines**;
- **99% of all stock adjustments**.

Guest lines look different from trade lines:

| | Guest | Identified |
|---|---|---|
| Median unit price | £3.36 | £1.95 |
| Median quantity | 1 | 5 |

That is the signature of a different channel (web and marketplace), not random loss.

**The dilemma has three parts:**
- **Dropping** these rows throws away money and operational evidence.
- **Segmenting** them needs a customer key they do not have.
- **Imputing** IDs (for example by country and date) would invent customers and contaminate the model.

Hence a third way: estimate probable shoppers with transparent rules.

### Slide 5: Reconstruct probable shoppers without inventing identities.

There are five rules. Section 3 has the detail.
1. Merge invoices with the same timestamp and country (231 invoices).
2. Set aside batch orders with more than 50 product lines.
3. Compare shopper-sized orders within the same country and calendar month.
4. Link orders that share at least 2 StockCodes.
5. Attach returns to the most recent matching order within 60 days. This attached 93 of the 391 cancellation invoices.

**Funnel:**

| Step | Count |
|---|---|
| Unattributed invoices | 8,752 |
| Remove zero-price adjustment invoices | −5,323 |
| Remove cancellation invoices | −391 |
| Sales invoices | 2,922 |
| Merged orders | 2,691 |
| Shopper-sized orders | 1,647 |
| **Pseudo-customers (ESTIMATE)** | **1,133** |

**What was set aside:** 1,044 batch orders worth **£2.49M**, which is 93% of guest product revenue. They have a median of 139–234 lines and 1–2 units per line, which looks like a daily consolidated web or marketplace feed booked to one invoice.

**Sensitivity:** the batch share is 96% at a 30-line threshold and 80% at 100 lines.

> **Fix before presenting:** node 2 on the slide reads "Exclude **Payables** orders". It should read "Exclude **batch** orders".

### Slide 6: Product overlap becomes a probabilistic identity signal.

The example network:
- A and B share 2 products → linked.
- B and C share 2 products → linked.
- C and D share only 1 product → **not** linked.

So A, B and C form one pseudo-customer through transitive links.

**Sensitivity to the shared-product threshold:**

| Shared products needed | Pseudo-customers | Repeat rate |
|---|---|---|
| ≥1 | 580 | 16% |
| **≥2 (used)** | **1,133** | **6%** |
| ≥3 | 1,280 | 4% |

**Always quote the repeat rate as 4–16%.** It is a **lower bound** on true repeat behaviour, because linking happens only within one month. Precision is limited by transitive chaining: the largest chain is 58 orders in one month, almost certainly one trade account.

**Guard rails:** pseudo-customers never get a real Customer ID and never enter the identified SOM.

### Slide 7: SOM turns multidimensional behaviour into a two-dimensional map.

Three stages:
1. **Customer as vector:** each customer becomes 11 features, 7 of them log-transformed.
2. **Competitive learning:** for each customer, the best matching unit (BMU) and its neighbours move toward that customer. This repeats 10,000 times.
3. **Map to segments:** K-Means runs on the neuron weights, and k is chosen by silhouette.

**Settings:** standard-scaled features · Gaussian neighbourhood · PCA initialisation · learning rate 0.5 · σ 1.5 · 10,000 iterations · seed 42 · grid side ≈ √(5·√N) · k tested from 3 to 7.

Sections 6–7 have the full explanation.

### Slide 8: The map reveals behavioural neighbourhoods, not arbitrary labels.

Component planes and diagnostics:

| Map | Grid | QE | TE | k (silhouette) |
|---|---|---|---|---|
| Identified reference | 20×20 | 1.00 | 0.208 | 4 (0.269) |
| Pseudo-customers (ESTIMATE) | 13×13 | 0.754 | 0.147 | 4 (0.378) |

The component-plane heatmaps on the slide (for example "Revenue") are illustrative. If asked, show the real planes from `plot_maps()` in `Guest_Pseudo_Customer_SOM.ipynb`.

Points to make:
- Names come from the component planes and the cluster medians, never from where a cluster sits on the map.
- A low error says the map fits the data. It does not say the segments are commercially useful.
- 400 or 169 neurons become 4 segments. **The grid size is not the cluster count.**

### Slide 9: Four segments explain very different revenue and service needs.

| Segment | Customers | % of identified revenue | Signature |
|---|---|---|---|
| Core wholesale | 2,686 (46%) | 69% (£12.00M) | Median 6 orders, 41-day recency, £341 AOV, 2% returns |
| Importer / pallet buyer | 512 (9%) | 22% (£3.82M) | 4 orders, 59-day recency, every account pays postage, mostly non-UK |
| Lapsed & consumer-like | 2,547 (44%) | 6% (£1.11M) | 1 order, 318 days ago |
| Returner | 107 (2%) | 3% (£494k) | 67% of value returned |

The original `EDA.ipynb` map (8 features, fixed k = 5) agrees on the core, importer and lapsed groups. Seasonal-stockist and high-AOV-occasional groups did not separate on this feature set.

### Slide 10: A small group of anonymous accounts holds most guest-channel revenue. (ESTIMATE)

The base for these shares is **£182k of pseudo-customer revenue**. It excludes the £2.49M of batch orders.

| Cluster | Pseudo-customers | % of pseudo revenue | Signature |
|---|---|---|---|
| Repeat web wholesaler | 27 | 57% (£103k) | 13 orders, 386 lines, postage on every account |
| Party-planner basket | 150 | 33% (£61k) | 1 order, 15 lines, £150 AOV |
| Single-gift buyer | 928 | 9% (£17k) | 2 lines, £9 AOV |
| Web returner | 28 | 1% (£1k) | 94% return rate |

6 of the 27 repeat web wholesalers are in EIRE.

### Slide 11: One customer base needs eight different interventions.

One action per segment:
- **Core wholesale:** account managers, with replenishment reminders at each customer's own cadence.
- **Importer:** lock in forward orders before Q4.
- **Lapsed:** one automated win-back before Q4, then suppress.
- **Identified returner:** fix product pages and packaging for the returned categories.
- **Repeat web wholesaler:** match delivery addresses to trade accounts and give them trade logins.
- **Party-planner:** six-week reorder email with the basket pre-filled.
- **Single-gift buyer:** free carriage above £25, plus an add-on panel.
- **Web returner:** no paid acquisition; feed the evidence into the packaging review.

**Biggest lever:** match the £2.49M batch feed to platform order references.

These are evidence-led recommendations, not tested outcomes.

**Effort and Value markers.** Each row on the slide carries one. They are the team's **indicative judgements, not measurements**, as the slide footnote says. If challenged:
- **Value** reflects the segment's revenue share and how many customers it touches.
- **Effort** reflects whether the action is automated (email, website rules) or needs people (account managers, warehouse address matching).

### Slide 12: Fix the data flow. Protect the revenue. Target the right customers.

Three moves:
1. Reconcile the batch feed.
2. Protect key relationships.
3. Improve customer economics.

**Closing line:** better attribution creates better segmentation, and better segmentation makes action precise.

**The ask:** a decision on the batch-feed match.

---

## 3. Pseudo-customers: the deterministic rules

### 3.1 Concept

The no-ID rows have no customer key. They do still have three things:
- a **timestamp**;
- a **country**;
- a **basket** of products.

The method treats these as evidence. Two orders placed in the same country, in the same month, that share several specific products were *probably* placed by the same shopper. This is **entity resolution** (record linkage) with explicit, auditable rules.

### 3.2 The rules and why each value was chosen

| Step | Rule | Technical reason | Business reason |
|---|---|---|---|
| 1. Merge | Same timestamp to the second + same country = one order | 231 invoices share a timestamp with another | Nobody places two web orders in the same second; the platform split one basket across invoice numbers |
| 2. Batch flag | More than 50 product lines = batch | Identified median is 12–16 lines; guest P90 is 234 and P99 is 581 | A 400-line invoice at one unit per line is a consolidated feed, not a person |
| 3. Blocking | Compare only within the same country and calendar month | These are the only hard keys in the row | Matches the analyst's definition of a repeat purchase |
| 4. Link | ≥2 shared StockCodes | At ≥1, anyone who bought the bestseller is linked; 2 is the smallest threshold that is unlikely to be coincidence | Tested at 1, 2 and 3 |
| 5. Transitive | Connected components (union-find) | Standard entity-resolution closure | A chain A–B–C is one shopper |
| 6. Returns | A cancellation attaches to the most recent same-country order within 60 days that shares ≥1 product | Deterministic: one return goes to one pseudo-customer | Covers the UK consumer cancellation window (see section 9.2) with margin |

### 3.3 Mathematics

Inside one country-month block with *n* orders and *p* products:

1. Build a binary **order × product** matrix **B** (n × p). `B[i,j] = 1` if order *i* contains product *j*.
2. Compute the **shared-product count matrix**: **S = B·Bᵀ** (n × n). `S[i,k]` is the number of products orders *i* and *k* have in common.
3. Build the **adjacency matrix**: `A[i,k] = 1` if `S[i,k] ≥ 2` and `i ≠ k`.
4. **Pseudo-customers** are the **connected components** of the graph *G = (orders, A)*.

Formally, orders *i* and *k* belong to the same pseudo-customer if there is a path *i = v₀, v₁, …, vₘ = k* where each consecutive pair shares at least 2 products.

**Cost:** B is sparse, so S is cheap to compute. Connected components run in O(n + edges). The whole step takes seconds on about 1,650 orders.

### 3.4 Code

This is the version re-implemented in `Guest_Pseudo_Customers_DBSCAN_HDBSCAN.ipynb`, section 7. It is the same logic as the original linking notebook.

```python
def overlap_rule(o, tf, thr=2):
    B = (tf > 0).astype(int)                     # sparse binary order x product matrix
    M = (B @ B.T).tocoo()                        # S = B·Bᵀ, shared-product counts per order pair
    key = (o.country + "|" + o.ts.dt.strftime("%Y-%m")).values   # country-month block
    m = (M.data >= thr) & (M.row != M.col) & (key[M.row] == key[M.col])  # keep edges: >=thr, not self, same block
    A = sp.coo_matrix((np.ones(m.sum()), (M.row[m], M.col[m])), shape=M.shape)  # adjacency
    return connected_components(A, directed=False)[1]          # component label = pseudo-customer id
```

**Merging split invoices** (`build_orders`):

```python
inv["order_id"] = inv.groupby(["ts", "country"]).ngroup()   # same second + same country -> one order
```

**Batch flag:**

```python
orders["batch"] = orders.lines > 50
```

**Return attribution:** for each cancellation, the code filters orders to:
- the same country;
- placed no more than 60 days before the cancellation;
- sharing at least one product with it.

It then assigns the cancellation to the most recent of those orders (`idxmax` on the timestamp).

**Features per pseudo-customer** (the 11 used by the SOM):
- recency;
- orders;
- revenue;
- AOV;
- lines;
- distinct products;
- units per line;
- average price;
- Q4 share;
- return rate;
- postage flag.

---

## 4. Why deterministic rules, and not an ML model or DBSCAN / HDBSCAN

This is the question reviewers will push hardest. The answer has **two parts**: a reason from first principles, and evidence from our own test.

### 4.1 From first principles

1. **There is no label, so supervised ML is impossible.** A classifier that says "same person / different person" needs training pairs with known answers. Guest rows have no ID by definition.
   - Identified customers could be used as training data, but they are a **different population**: trade accounts with wide, repetitive wholesale baskets.
   - A model trained on them would learn trade behaviour and apply it to web shoppers. That is a domain shift we cannot measure, because the guest truth is unknown.
2. **Unsupervised ML answers a different question.** Clustering finds **similar** orders. Identity resolution needs **same-source** orders.
   - Two strangers buying the Regency cakestand and party bunting in the same week are similar, but they are not one person.
   - Similarity is necessary for identity, but it is not sufficient.
3. **Every rule can be explained, audited and tuned.**
   - Each threshold (1 second, 50 lines, same month, 2 shared products, 60 days) is a business-readable parameter with a sensitivity range.
   - A manager can ask "why are these two orders one shopper?" and get an exact answer: "they share these two products in March in the UK".
   - A distance in a 51-dimensional embedding cannot be explained that way.
4. **The rules are reproducible and stable.** The same data always gives the same pseudo-customers.
   - ML clustering depends on feature weights, scaling, random seeds and hyperparameters such as `eps` and `min_cluster_size`.
   - Small changes in those reshape the groups, as section 5.5 shows.
5. **This is industry-standard practice.** Entity resolution normally starts with **deterministic matching** (exact or rule-based keys). It moves to probabilistic or ML matching only when labelled pairs exist to calibrate it.
   - The classic probabilistic framework, **Fellegi–Sunter** (1969), still needs match/non-match probabilities estimated from data with known matches.
   - Our rules are a **deterministic blocking-and-matching scheme**:
     - **blocking:** country × month;
     - **matching:** at least 2 shared products;
     - **closure:** transitive.
6. **Proportionality.** The pseudo-customer layer covers **£182k, about 0.9% of product revenue**. The big money (£2.49M) is in batch feeds, which no method can split into people.
   - Building a heavy ML pipeline for 0.9% of revenue adds complexity and risk with little upside.
   - The real fix is operational: match the batch feed to platform order references.
7. **Estimates must stay estimates.** The rules make clear what the evidence is and is not, so the ESTIMATE label is honest.
   - An ML model's output tends to be trusted as "the model found customers", which overstates certainty.

### 4.2 From evidence: our ground-truth test

`Guest_Pseudo_Customers_DBSCAN_HDBSCAN.ipynb` ran DBSCAN and HDBSCAN on the 1,632 guest shopper orders.

**On guest orders:**

| | Overlap rule | DBSCAN | HDBSCAN |
|---|---|---|---|
| Pseudo-customers | 1,120 | 1,130 | 956 |
| With 2+ orders | 71 (6%) | 151 (13%) | 372 (39%) |
| Largest group | 58 orders | 139 orders | 12 orders |
| Multi-order groups spanning more than one month | 0 | 100 | 263 |
| Agreement with the overlap rule (ARI) | — | 0.18 | 0.05 |

**The validation.** We then hid the IDs of **323 real identified customers (1,636 orders)**, ran every method, and scored the results against the truth.

| | Overlap rule | DBSCAN | HDBSCAN |
|---|---|---|---|
| Pair precision, all pairs | 0.01 | 0.39 | 0.43 |
| Pair precision, same country-month | 0.01 | 0.21 | 0.30 |
| Pair recall, same country-month | **0.45** | 0.15 | 0.13 |
| ARI vs true customers | 0.00 | 0.12 | 0.07 |

**How to read it:**

- **HDBSCAN:** 57–70% of the order pairs it puts together belong to **different** people, and it finds only about one in eight true same-customer pairs.
  - Its 39% "repeat rate" is mostly look-alike shoppers.
  - Even after a grid search over feature weights, the best ARI is 0.08. Tuning did not fix it.
- **DBSCAN** is fragile. Moving `eps` from the 20th to the 60th percentile of the k-distance curve moves the noise share from 80% to 40%. The largest cluster grows from 19 to 276 orders, and a 139-order "person" is not a person.
- **The overlap rule also fails on trade data, in the opposite direction.**
  - Trade accounts all buy the same wholesale bestsellers, so transitive chaining merges almost everyone (precision 0.01).
  - It does recover 45% of true within-month pairs: it finds real repeats, but over-merges.
  - Guest web baskets are much narrower (median 2–4 lines) and overlap far less, so chaining is a smaller problem on guest data. That is why the guest output has 1,120 sensible groups and only one large chain.
  - Its failure mode is visible and bounded: chains can be inspected, and the threshold can be raised.

### 4.3 The verdict to say out loud

> "We tested density clustering explicitly. It finds similar baskets, not the same person: on customers whose identity we know, most of the pairs it joins are different people. So we kept transparent deterministic rules for identity, labelled every result an estimate, quoted the repeat rate as a 4–16% range, and used HDBSCAN where it is strong: finding recurring basket types for assortment design. The real fix is not a better algorithm; it is matching the batch feed to platform order references."

**Where HDBSCAN *is* used:** basket archetypes. With place and time removed, `min_cluster_size=15` finds 14 basket types.
- **Archetype 0:** 280 orders, 41% of shopper-order revenue, median 25.5 lines, £258 median order, 100% carry postage.
- **Archetype 6:** small-reseller jumbo-bag orders at 5 units per line.
- **The rest:** coherent gift themes such as hanging-heart T-lights, party balloons and scented candles.

**A possible future hybrid** is to link two orders only if they fall in the same HDBSCAN cluster *and* share at least 1 product. Validate it the same way before use.

---

## 5. DBSCAN and HDBSCAN explained

### 5.1 Concept

**Density-based clustering** says a cluster is a region where points are packed closely together, separated from other clusters by sparse regions. Points in sparse regions are **noise**: they belong to no cluster.

This gives three advantages over K-Means:
- **No fixed k.** The number of clusters falls out of the data.
- **Any shape.** Clusters can be elongated or irregular, not just round.
- **Outliers are left alone.** They are not forced into the nearest cluster.

### 5.2 DBSCAN: the maths

DBSCAN (Ester et al., 1996) has two parameters: the radius **ε** and the minimum neighbour count **minPts** (`min_samples` in scikit-learn).

- **ε-neighbourhood** of a point *p*: N_ε(p) = { q : d(p, q) ≤ ε }.
- **Core point:** |N_ε(p)| ≥ minPts (the count includes *p*).
- **Directly density-reachable:** *q* is directly reachable from *p* if *p* is a core point and q ∈ N_ε(p).
- **Density-reachable:** reachable through a chain of core points.
- **Cluster:** a maximal set of points that are density-connected to each other.
- **Border points** are reachable but are not core points.
- **Noise** is everything not reachable from any core point. Its label is −1.

**Choosing ε (k-distance heuristic):**
1. For every point, compute the distance to its k-th nearest neighbour.
2. Sort those distances and plot them.
3. The "knee" in the curve separates dense points from sparse ones.

On our data the curve has no sharp knee, which is typical for basket data. We used the 40th percentile and showed the sensitivity to that choice.

**Weakness:** one global ε cannot fit clusters of different densities. That is exactly what we saw.

### 5.3 HDBSCAN: the maths

HDBSCAN (Campello, Moulavi & Sander, 2013) removes ε by considering **every** density level at once.

1. **Core distance:** core_k(p) is the distance from *p* to its k-th nearest neighbour, where k = `min_samples`.
2. **Mutual reachability distance:** d_mreach(a, b) = max{ core_k(a), core_k(b), d(a, b) }. This pushes sparse points further away from everything, which stabilises the result.
3. Build a **minimum spanning tree** on the mutual reachability distances.
4. Remove edges in decreasing order of weight. This produces a **cluster hierarchy**, equivalent to running DBSCAN at every ε.
5. **Condense** the tree. Any split that produces fewer than `min_cluster_size` points is treated as points "falling out" of a cluster, not as a new cluster.
6. **Select clusters** by stability. For a cluster C with λ = 1/distance:

   stability(C) = Σ over points p in C of ( λ_p − λ_birth(C) )

   - **`eom`** (excess of mass) picks the most stable set of clusters overall.
   - **`leaf`** picks the finest leaves, which gives many small, tight clusters. That suits person-sized groups.
7. Each clustered point gets a **membership probability**. In our run, 83% of clustered orders have a probability of 0.8 or more.

### 5.4 Code (`Guest_Pseudo_Customers_DBSCAN_HDBSCAN.ipynb`)

**Features.** Each order becomes a 51-dimensional vector built from three blocks:

```python
tf   = TfidfVectorizer(token_pattern=r"\S+", binary=True).fit_transform(o.basket)   # order x StockCode, IDF down-weights bestsellers
comp = normalize(TruncatedSVD(30, random_state=SEED).fit_transform(tf)) * W_COMP    # 30-dim basket embedding, unit length, weight 3
shape = StandardScaler().fit_transform(np.c_[log1p(lines), log1p(units), log1p(revenue),
                                             log1p(units/lines), log1p(avg_price), postage])
place = pd.get_dummies(o.country) * W_CTRY / sqrt(2)          # one-hot country, weight 10 (two one-hot differences = sqrt(2))
time  = days_since_start / 30 * W_TIME                         # 30 days = 1 unit, weight 0.5
X = np.hstack([comp, shape, place, time])
```

**Why each piece:**
- **TF-IDF** makes rare shared products count more than shared bestsellers.
- **SVD** reduces about 3,000 sparse product columns to a dense space where Euclidean distance is meaningful.
- **Logs** tame the heavy tails in size and value.
- **The weights** were chosen by a grid search against the identified ground truth (w_comp ∈ {2,3,5}, w_time ∈ {0.5,1,3}, w_country ∈ {3,10}).

**Clustering:**

```python
nn  = NearestNeighbors(n_neighbors=2).fit(X); kd = np.sort(nn.kneighbors(X)[0][:, 1])   # k-distance curve
EPS = np.quantile(kd, 0.40)
lab_db  = DBSCAN(eps=EPS, min_samples=2).fit_predict(X)
lab_hdb = HDBSCAN(min_cluster_size=2, min_samples=1, cluster_selection_method="leaf").fit(X).labels_
```

`min_cluster_size=2` lets a two-order repeat shopper form a cluster. Noise orders (label −1) become one-order pseudo-customers through `to_pseudo()`.

**Validation (section 8 of the notebook):**
- Identified customers are sampled at random until their shopper-sized orders total about 1,650. This keeps each customer's full history.
- The IDs are hidden and every method is run.
- **Pair precision and recall** are computed with `sklearn.metrics.cluster.pair_confusion_matrix`:
  - precision = TP / (TP + FP) over all order pairs the method puts together;
  - recall = TP / (TP + FN) over all pairs that truly belong to one customer;
  - both are also computed within each country-month.
- **ARI** (adjusted Rand index) is computed with `adjusted_rand_score`. ARI is 0 for random agreement and 1 for perfect agreement.

**Archetypes:**

```python
Xa, _ = featurise(go, place_time=False)          # drop country and time
HDBSCAN(min_cluster_size=15, min_samples=5, cluster_selection_method="eom").fit_predict(Xa)
```

### 5.5 Results

These are the tables in section 4.2. The DBSCAN sensitivity to ε:

| ε quantile | Clusters | Noise share | Largest cluster |
|---|---|---|---|
| 0.2 | 100 | 80% | 19 |
| 0.3 | 126 | 70% | 68 |
| 0.4 | 151 | 60% | 139 |
| 0.5 | 179 | 50% | 151 |
| 0.6 | 158 | 40% | 276 |

**Exports:**
- `guest_pseudo_customers_HDBSCAN_ESTIMATE.csv`
- `guest_orders_with_HDBSCAN_ids_ESTIMATE.csv`
- `pseudo_customer_method_comparison.csv`
- `pseudo_customer_validation_identified.csv`

---

## 6. The Self-Organizing Map explained

### 6.1 Concept

A SOM (Kohonen, 1982) is a grid of **neurons** (for example 13×13). Each neuron holds a **weight vector** in the same 11-dimensional space as the customers.

Training repeats one loop:
1. Show the map one customer.
2. Find the neuron closest to that customer, called the **best matching unit (BMU)**.
3. Pull the BMU, and to a lesser degree its grid neighbours, toward the customer.

After thousands of steps:
- each neuron represents a small "type" of customer;
- **neighbouring neurons represent similar types**.

The grid becomes a 2-D map of an 11-D customer base, where distance on the map means behavioural similarity. This property is called **topology preservation**.

### 6.2 Why SOM for this project

| Method | Why it is weaker here |
|---|---|
| K-Means alone | Assumes round, equal-size clusters, and k must be fixed up front. A few £100k+ accounts pull the centroids |
| Hierarchical | No natural way to view 11 features at once, and the dendrogram cut is arbitrary |
| DBSCAN / HDBSCAN | RFM-style features form one dense blob, so they return one cluster plus noise. The ID-resolution test in section 4 shows the same limit for identity |
| Gaussian mixture | Same shape assumptions as K-Means, plus Gaussianity, which skewed spend violates even after logging |
| Autoencoder | Too few rows (5,852 and 1,133) to train reliably. Results vary between runs and are hard to explain |
| Supervised | No churn or value label exists |

**What SOM gives that the others do not:**
- **Topology:** a customer drifting from a loyal cell toward a lapsing cell can be tracked.
- **Component planes:** management can read where each feature runs high or low.
- **An outlier corner:** extreme accounts sit in one region instead of distorting every cluster.
- **No k up front:** the number of segments is chosen afterwards.

### 6.3 The maths

**Notation:**
- Customers: x ∈ ℝ¹¹.
- Neuron *j* has a grid position r_j and a weight w_j ∈ ℝ¹¹.

**1. Competition: find the BMU**

c(x) = argmin over j of ‖x − w_j‖₂

**2. Cooperation: the Gaussian neighbourhood on the grid**

h_{c,j}(t) = exp( −‖r_c − r_j‖² / (2σ(t)²) )

**3. Adaptation: the weight update**

w_j(t+1) = w_j(t) + η(t) · h_{c,j}(t) · ( x − w_j(t) )

**4. Decay over training.** MiniSom's default decay, with T = 10,000 iterations:
- η(t) = η₀ / (1 + t/(T/2))
- σ(t) = σ₀ / (1 + t/(T/2))
- Here η₀ = 0.5 and σ₀ = 1.5.

Early in training, the map organises globally. Later, it fine-tunes locally.

**5. Initialisation.** Weights are spread along the first two principal components of the data (`pca_weights_init`). This gives faster and more reproducible convergence than random starts.

**6. Grid size (Vesanto's rule of thumb).** The number of neurons is about 5·√N. For a square grid, side ≈ √(5·√N):

| Population | N | Neurons (5·√N) | Grid |
|---|---|---|---|
| Identified | 5,852 | ≈ 382 | 20×20 |
| Pseudo-customers | 1,133 | ≈ 168 | 13×13 |

**7. Quality measures**
- **Quantisation error (QE):** QE = (1/N) Σ ‖x_i − w_c(x_i)‖. This is the average distance from each customer to its BMU, and measures fit.
- **Topographic error (TE):** the share of customers whose 1st and 2nd closest neurons are **not** adjacent on the grid. This measures how well the map preserves topology. Below about 0.25 is the working threshold.
- **U-matrix:** for each neuron, the average distance to its grid neighbours' weights. High values (light on the plot) mark the borders between groups.

### 6.4 Feature engineering for the SOM

There are 11 features per customer (or pseudo-customer):

| Feature | Definition |
|---|---|
| recency | days from the last order to the analysis date (last date + 1) |
| orders | distinct invoices (orders, for pseudo-customers) |
| revenue | product revenue |
| aov | revenue / orders |
| lines | number of invoice lines |
| distinct_products | number of distinct StockCodes |
| avg_units_per_line | units / lines |
| avg_price | average unit price |
| q4_share | Sep–Dec revenue / revenue |
| return_rate | returned value relative to sales |
| any_postage | 1 if the customer ever had a POST, DOT or C2 line |

**Transformations:**
- **`log1p`** is applied to the 7 skewed features: orders, revenue, AOV, lines, distinct products, units per line, average price. Without it, a £600k account would dominate every Euclidean distance.
- **`StandardScaler`** then sets mean 0 and standard deviation 1 for every feature, so each feature has an equal say.

Note on return rate:
- In the identified notebook it is returns ÷ revenue, capped at 1.
- For pseudo-customers it is returns ÷ (sales + returns).
- Both lie in [0, 1] and rank customers the same way. If anyone asks, mention the difference.

### 6.5 Code walkthrough (`Guest_Pseudo_Customer_SOM.ipynb`)

**1. Load.** Load the pseudo-customer and order CSVs from the linking notebook, plus the raw data. Set `ANALYSIS_DATE = last date + 1 day`.

**2. Features and scaling:**

```python
Xp = pc[FEATURES].astype(float); Xp[LOG] = np.log1p(Xp[LOG])
Xp_s = StandardScaler().fit(Xp).transform(Xp)
```

**3. Train:**

```python
def fit_som(Xs, seed=42, iters=10000):
    side = int(round(np.sqrt(5 * np.sqrt(len(Xs)))))                   # Vesanto grid size
    som = MiniSom(side, side, Xs.shape[1], sigma=1.5, learning_rate=0.5,
                  neighborhood_function="gaussian", random_seed=seed)
    som.pca_weights_init(Xs)                                            # PCA initialisation
    som.train_random(Xs, iters)                                         # 10,000 random-order updates
    print(som.quantization_error(Xs), som.topographic_error(Xs))        # QE, TE
    return som, side
```

**4. BMU per customer:**

```python
win = np.array([som.winner(x) for x in Xs])   # stored as bmu_x, bmu_y
```

**5. Cluster the codebook** (section 7). Each customer then inherits its BMU's cluster:

```python
pc["cluster"] = neuron_cl[pc.bmu_x, pc.bmu_y]
```

**6. Plot** the U-matrix (`som.distance_map()`), the cluster grid with hit counts, and one **component plane** per feature (`som.get_weights()[:, :, j]`).

**7. Profile** each cluster: counts, revenue, the median of every feature, revenue share and repeat share.

**8. Name** each cluster. An automatic rule (z-scores of cluster medians, giving tags such as "Repeat big-basket" or "Lapsed") is kept for audit. Plain names are assigned by the analyst after reading the planes and profiles.

**9. Overlays:** country crosstab, and product-category mix (regex categoriser on Description).

**10. Reference SOM.** Rebuild the same 11 features for the 5,852 identified customers and run the same `fit_som` and `cluster_codebook`. The like-for-like settings make the two maps comparable.

**11. Management view:**
- identified clusters + pseudo clusters + the batch line = total product revenue (£20.11M);
- export 5 CSVs.

**`EDA.ipynb`** has the first SOM: identified customers only, 8 RFM-style features, k fixed at 5. It is kept as the exploratory result. It agrees with the reference map on the core, importer and lapsed groups.

---

## 7. From neurons to segments

A SOM gives 169 or 400 neurons, not business segments. Segments come from a **second step**.

### 7.1 K-Means on the codebook

```python
def cluster_codebook(som, side, Xs, ks=range(3, 8)):
    W = som.get_weights().reshape(-1, Xs.shape[1])           # neurons x 11 codebook
    scores = {k: silhouette_score(W, KMeans(k, n_init=20, random_state=42).fit_predict(W)) for k in ks}
    k = max(scores, key=scores.get)                           # best k by silhouette
    labels = KMeans(k, n_init=20, random_state=42).fit_predict(W).reshape(side, side)
    return labels, k
```

**Why cluster the neurons instead of the customers?**
- The codebook is a smoothed, de-noised summary of the data.
- Outliers sit in their own neurons, so they cannot drag the centroids.
- K-Means on a few hundred prototypes is stable (n_init = 20).

This two-level approach (SOM, then clustering of the prototypes) is the standard method from Vesanto & Alhoniemi (2000).

**K-Means objective:** minimise Σ_k Σ_{w ∈ C_k} ‖w − μ_k‖².

### 7.2 Silhouette

For a point *i*:
- a(i) = the mean distance to other points in its own cluster;
- b(i) = the lowest mean distance to the points of any other cluster.

s(i) = (b(i) − a(i)) / max(a(i), b(i)), which lies in [−1, 1]. The overall score is the mean of s(i).

**Results:**
- k = 4 maximised the silhouette in both maps: **0.378** for pseudo-customers and **0.269** for identified customers.
- The values are moderate, which is normal for behavioural data with overlapping segments.

### 7.3 Naming

Names come from reading the component planes and the cluster medians, **never from position on the map**. Examples:
- **Returner:** the region where the return-rate plane is hot.
- **Importer:** the region where the postage plane is 1 and AOV is high.

The automatic name is kept in the export so the naming can be audited.

---

## 8. Code base map and libraries

### 8.1 Pipeline

```
retail.xlsx / retail.csv
  ├─ EDA.ipynb ─────────────── cleaning, missing values, seasonality, first SOM (8 features, k=5)
  ├─ Guest_Pseudo_Customers.ipynb ── classify lines → guest rows → merge split invoices → batch flag
  │                                   → overlap linking (B·Bᵀ, connected components) → returns → CSVs
  ├─ Guest_Pseudo_Customer_SOM.ipynb ─ 11 features → MiniSom 13×13 (pseudo) and 20×20 (identified)
  │                                   → K-Means on codebook (silhouette) → profiles, names, overlays → CSVs
  └─ Guest_Pseudo_Customers_DBSCAN_HDBSCAN.ipynb ─ TF-IDF+SVD features → DBSCAN / HDBSCAN
                                      → comparison with overlap rule → ground-truth validation → archetypes
```

### 8.2 Libraries

| Library | Version (DBSCAN notebook environment) | Used for |
|---|---|---|
| **pandas** | 2.3.3 | Loading, cleaning, groupby aggregation, feature tables, CSV export |
| **NumPy** | 2.3.5 | Arrays, log transforms, vector maths |
| **scikit-learn** | 1.8.0 | `StandardScaler`, `KMeans`, `silhouette_score`, `DBSCAN`, `HDBSCAN` (native since 1.3), `NearestNeighbors`, `TfidfVectorizer`, `TruncatedSVD`, `normalize`, `PCA`, `adjusted_rand_score`, `pair_confusion_matrix` |
| **SciPy** | 1.16.3 | `scipy.sparse` matrices and `csgraph.connected_components` (overlap linking); `stats` in EDA |
| **MiniSom** | (pip `minisom`; SOM notebooks) | SOM training: `MiniSom`, `pca_weights_init`, `train_random`, `winner`, `quantization_error`, `topographic_error`, `distance_map`, `get_weights` |
| **Matplotlib** | 3.10.0 | All charts, U-matrix and component planes (`pcolor`), k-distance plot |
| **seaborn** | 0.13.2 | EDA plots |
| **openpyxl** | 3.1.5 | Reading `retail.xlsx` through pandas |
| **pyarrow** | — | Parquet cache (`retail_cache.parquet`) for fast re-runs |
| `re`, `warnings`, `os` | stdlib | Regex classification of StockCodes and categories |

**Reproducibility:**
- `SEED = 42` everywhere (SOM, KMeans, SVD, sampling).
- `n_init = 20` for K-Means.
- All thresholds sit in one parameter cell (BATCH_LINES = 50, the 60-day return window, Q4 months, and so on).

---

## 9. Business: intrinsic assumptions, industry practice, limitations

### 9.1 Intrinsic assumptions (state them, do not hide them)

| Area | Assumption | Consequence if wrong |
|---|---|---|
| **Value** | Revenue stands in for value, because margin and cost are absent. Revenue minus returns is the proxy for profitability | A high-revenue, low-margin segment may be over-prioritised |
| **Channel** | A missing Customer ID marks the web and marketplace channel, not random data loss | Supported by the price, quantity, postage and adjustment signatures. If wrong, the guest analysis still describes those rows correctly |
| **Batch** | Orders over 50 lines are platform feeds, not individuals | Checked: the conclusion holds from 30 to 100 lines (96–80% batch share) |
| **Identity** | Same country + same month + ≥2 shared products = probably one shopper | Over-merging of bestseller buyers; under-linking across months. Quoted as a 4–16% range |
| **Repeat** | A repeat means a second purchase within the same calendar month (the analyst's decision) | Lower bound on true repeat behaviour |
| **Returns** | A return is an engagement signal and stays as a feature. Customers are not excluded for returning | Pseudo-customers with an attached return repeat at 38% vs 4% |
| **Season** | Sep–Dec is the peak. Quiet months are not churn | Churn must be defined against each customer's own cadence |
| **Representativeness** | 2010 and 2011 are typical years | Dec 2011 is partial and excluded from YoY comparisons |
| **Country** | Only the UK (about 91% of customers) supports percentage-based segment actions | For other countries, use absolute counts and account-level handling |
| **Segments** | A segment is a description of past behaviour, not a prediction | Recommendations need testing |
| **Causality** | None claimed | E.g. guest demand does **not** lead trade demand: correlation is 0.22 at lag 0 and −0.03 at lag +1 |

### 9.2 Standard industry practice and how the project aligns

- **RFM segmentation (Recency, Frequency, Monetary)** is the retail baseline. Our 11 features extend RFM with:
  - basket width (lines, distinct products);
  - pack behaviour (units per line, price);
  - seasonality (Q4 share);
  - service cost (return rate, postage).

  The SOM then segments them without hand-cut RFM score bins.
- **Pareto / customer concentration (80/20).** Our split is 77% of revenue from 20% of customers, which is typical of B2B wholesale. Standard practice is **tiered service**: key-account management for the head, automated or digital journeys for the tail. That is the logic behind Slide 11.
- **Customer lifetime value (CLV).** The usual practice is to model CLV, for example BG/NBD + Gamma-Gamma models. We did not, because there is no margin data and only two years of history. Revenue per customer and recency are used as proxies. A CLV model is the natural next step once margin is available.
- **Churn in non-contractual settings.** Industry practice defines churn relative to each customer's own inter-purchase time and the season, not a fixed "90 days inactive" rule. Our core wholesale cadence is about monthly, and seasonal buyers return each autumn. That is why Slide 3 warns against reading February as churn.
- **Win-back.** Standard practice is a single, time-boxed reactivation attempt before the peak, then suppression to protect sender reputation and cost. Response rates on long-lapsed one-time buyers are low. This is why the Lapsed action is "one win-back, then suppress".
- **B2B replenishment and forward orders.** Wholesalers commonly secure pre-season (forward) orders from large importers to plan stock and production. Our importer segment is 512 accounts carrying 22% of revenue, so losing one is material.
- **Free-shipping thresholds.** Setting a threshold just above the typical basket is a common e-commerce lever to raise order value. The single-gift median is £9 AOV, and the £25 threshold is a **test**, not a proven uplift.
- **Returns.** UK distance-selling rules (the Consumer Contracts Regulations 2013) give consumers 14 days to cancel after delivery and then 14 days to send goods back. That is roughly 28 days in total. Our 60-day attribution window covers this with margin for processing and trade returns. Common industry practice for reducing returns is better product information (dimensions, materials, photos) and packaging for fragile lines, which is our recommendation.
- **Entity resolution and identity.** Standard customer-data practice is a **deterministic match first** (exact keys: account ID, email, order reference), then probabilistic matching calibrated on known matches. Our biggest recommendation, matching invoice IDs to platform order references, is exactly the deterministic-key fix. The pseudo-customer rules are a stopgap until it is done.
- **Data governance.** Stock corrections should not be booked as sales invoices. 5,323 zero-price invoices (335,575 units) sit in the sales system. Industry practice is a separate document type for adjustments, so the shrinkage and sales series are clean.
- **Segment governance.**
  - Refit segments periodically, for example quarterly.
  - Track movement between segments; the SOM topology helps here.
  - Re-check segment names after each refit.
  - Never join an estimated record to a real ID without confirmation.

### 9.3 Limitations to acknowledge

- **No margin, cost or customer-level demographics.** Profitability is approximated.
- **Pseudo-customers are estimates.** Repeat rate is a range; precision is limited by transitive chaining; the linking window is one month.
- **The batch feed** (£2.49M) cannot be split into people from this data.
- **Cluster interpretation is analyst-assigned.** It is auditable through the automatic names, but it is a judgement.
- **Silhouettes are moderate** (0.27–0.38). The segments overlap at their edges. This is normal for behaviour, but say it.
- **Only two years of data,** one of which is partial at the end.
- **Recommendations are not experimentally validated.** Each should be run as a test with a control group.

### 9.4 Root cause in one sentence

The web and marketplace platform books orders without passing the customer reference into the invoicing system, and stock corrections are typed as invoices. As a result, a fifth of the file has no key and the channel was misread.

---

## 10. Likely questions and answers

**Q. Why not just drop the rows without a Customer ID?**
They hold £2.67M (13%) of product revenue, 28% of returns, 67% of postage lines and 99% of stock adjustments. They are a different channel, not noise.

**Q. Why not impute the IDs?**
Imputation by country and date would invent customers with fake recency and frequency, and contaminate the segmentation.

**Q. Why not use machine learning to create pseudo-customers?**
- No labels exist, so supervised learning is impossible.
- Unsupervised clustering groups *similar* orders, not *same-person* orders.
- We tested DBSCAN and HDBSCAN against known customers: most of the pairs they join are different people (pair precision 0.30–0.43), and tuning did not fix it.
- The deterministic rules are transparent, reproducible and tunable, and their failure mode is visible.

**Q. Isn't the overlap rule worse on your validation (precision 0.01)?**
- On *trade* data, yes. Wholesale accounts all buy the same bestsellers, so chaining merges everyone.
- Guest web baskets are narrow (median 2–4 lines) and rarely overlap, so on guest data the rule behaves as intended (1,120 groups, one 58-order chain).
- That is also why the repeat rate is quoted as a range and every figure is labelled ESTIMATE.

**Q. Is 1,133 the number of web customers?**
No. It is an estimate of shoppers behind 1,647 shopper-sized orders, and it is not comparable to 5,852 real accounts.

**Q. Why SOM instead of K-Means?**
SOM preserves topology, gives readable component planes, isolates outliers and does not need k up front. K-Means is used *on top of* the SOM, on the neurons, to draw the segment boundaries.

**Q. Did the SOM choose 4 segments?**
No. The SOM produced 169 or 400 neurons. K-Means on those neurons, with k chosen by silhouette across 3–7, produced 4.

**Q. Do low QE and TE prove the segments are right?**
No. They prove the map fits the data and preserves neighbourhoods. Commercial validity comes from the profiles and from testing the actions.

**Q. Does guest demand predict trade demand?**
No. Correlation of monthly unit growth is 0.22 at lag 0 and −0.03 at lag +1, across 1,601 products sold in both channels.

**Q. What single action matters most?**
Match the £2.49M batch feed to the platform's order references. This recovers attribution for 93% of guest product revenue without changing checkout.

---

## Appendix A. Numbers most likely to be asked

| Topic | Figure |
|---|---|
| Rows / invoices / countries | 1,067,371 / 53,628 / 43 |
| Customers | 5,942 raw, 5,852 modelled |
| Missing Customer ID | 22.8% of rows |
| Product revenue | £20.11M = identified £17.43M + guest £2.67M |
| Guest batch / shopper orders | £2.49M (93%) / £182k (7%) |
| Pseudo-customers | 1,133 from 1,647 orders (ESTIMATE) |
| Repeat rate | 4–16%, with 6% at the rule used |
| Q4 share | 47% identified, 54.5% guest |
| Concentration | Top 20% = 77% of revenue; 27.6% one-time buyers = 3.2% |
| Map quality | Identified 20×20, QE 1.00, TE 0.208, silhouette 0.269; pseudo 13×13, QE 0.754, TE 0.147, silhouette 0.378 |
| HDBSCAN test | Pair precision 0.43 (all) / 0.30 (same month); recall 0.13; ARI 0.07 |
| Zero-price adjustments | 6,136 rows, 5,323 invoices, 335,575 units |
| EIRE | 3 key accounts worth £592k + 26 web pseudo-customers worth £30k |

## Appendix B. References

- Kohonen, T. (1982). *Self-organized formation of topologically correct feature maps.* Biological Cybernetics.
- Vesanto, J. & Alhoniemi, E. (2000). *Clustering of the self-organizing map.* IEEE Transactions on Neural Networks.
- Ester, M., Kriegel, H.-P., Sander, J. & Xu, X. (1996). *A density-based algorithm for discovering clusters (DBSCAN).* KDD.
- Campello, R., Moulavi, D. & Sander, J. (2013). *Density-based clustering based on hierarchical density estimates (HDBSCAN).* PAKDD.
- Fellegi, I. & Sunter, A. (1969). *A theory for record linkage.* Journal of the American Statistical Association.
- Rousseeuw, P. (1987). *Silhouettes: a graphical aid to the interpretation and validation of cluster analysis.*
- Chen, D. (2012). *Online Retail* datasets, UCI Machine Learning Repository.
