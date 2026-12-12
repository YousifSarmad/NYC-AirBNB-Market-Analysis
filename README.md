<div align="center">

# 🗽 NYC Airbnb Market Analysis

**What do 11 months of Airbnb data say about New York's economy? A housing law rewrote the market, prices are climbing fastest in the outer boroughs, and the next hot spots are showing up early.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C)
![Data](https://img.shields.io/badge/data-Inside_Airbnb_NYC-FF5A5F?logo=airbnb&logoColor=white)

<img src="assets/demand-vs-price.png" alt="Demand vs price score by neighbourhood: Bronx and Queens cluster in the high-demand, low-price quadrant" width="760">

*Top-left = high demand per listing but low prices. Bronx and Queens neighbourhoods cluster there.*

</div>

---

## At a glance

| | |
|---|---|
| Listing rows (11 monthly snapshots) | **397,719** → 43,037 unique listings |
| Raw review rows | **10.9M** → **1.1M** after deduplication (9.8× duplicated across snapshots) |
| Reviews in the analysis window | **142,923** (Apr 2025 – Apr 2026) |

## Three hypotheses, three findings

### H1: Demand is concentrated in a few places ✅

**Manhattan + Brooklyn = 78.3% of all reviews.** The Bronx and Staten Island together make up just 3.6%, despite their large populations. Midtown alone (12,720 reviews) beats the entire Bronx.

### H2: Local Law 18 restructured the market ✅

Since NYC's short-term rental law (enforced Sept 2023), **~85% of listings require a 30+ night minimum**, and that held steady in all 11 snapshots (84.2–85.9%). Only about **15% of the market is still truly short-term**, and the rest now competes with regular long-term rentals.

| Brooklyn | Staten Island | Bronx | Queens | Manhattan |
|---|---|---|---|---|
| 87.4% | 85.9% | 85.8% | 85.2% | 81.2% |

### H3: Prices are rising fastest in the outer boroughs ✅

Citywide median nightly price went from **$151 → $166 (+9.9%)** across the 8 snapshots with price data. Nearly all of the rise came in the last two months.

| Borough | Then → Now | Change |
|---|---|---|
| **Bronx** | $93 → $106 | **+14.0%** |
| **Queens** | $101 → $114 | **+12.9%** |
| Brooklyn | $132 → $144 | +9.1% |
| Staten Island | $100 → $104 | +4.0% |
| Manhattan | $220 → $223 | +1.4% |

<img src="assets/price-by-borough.png" alt="Median nightly price by borough over time" width="760">

## Bonus: where's the next opportunity?

I built a **neighbourhood Opportunity Score** (reviews ÷ active listings, minimum 10 listings) as a demand-vs-supply proxy, then plotted it against price (the chart at the top). Several **Bronx and Queens neighbourhoods sit in the high-demand, low-price quadrant**, while Manhattan clusters at high price with lower demand per listing. *Limit: reviews stand in for demand, and the score ignores quality, seasonality and real occupancy.*

## How the data was cleaned

```mermaid
flowchart LR
    A["11 monthly snapshots<br/>listings + reviews"] --> B["Deduplicate reviews<br/>10.9M → 1.1M<br/>(listing_id + date)"]
    B --> C["Filter to<br/>Apr 2025 – Apr 2026"]
    A --> D["Split listings<br/>all (host/area analysis)<br/>vs priced (latest, valid price)"]
    D --> E["Cap price at $1,500/night<br/>99th pct = $1,080"]
    C & E --> F["H1 demand · H2 LL18<br/>H3 pricing · Opportunity score"]
```

<details>
<summary>📊 More charts</summary>

<img src="assets/reviews-by-borough.png" alt="Total review volume by borough" width="600">
<img src="assets/ll18-30plus-share.png" alt="Share of listings requiring 30+ night minimum, by month" width="600">
</details>

## Run it

```bash
pip install -r requirements.txt
jupyter notebook nyc_airbnb_market_analysis.ipynb
```

Data: NYC monthly snapshots from [Inside Airbnb](http://insideairbnb.com/get-the-data/) (CC BY 4.0). They aren't included here, so put them in `data/` as `listings (1).csv` … `listings (11).csv`, with the matching `reviews` files.

---

Part of my MMAI coursework at the Schulich School of Business. **Yousif Sarmad** · [LinkedIn](https://www.linkedin.com/in/yousif-sarmad-16794692) · [GitHub](https://github.com/YousifSarmad)
