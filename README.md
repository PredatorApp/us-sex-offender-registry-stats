# U.S. Public Sex Offender Registry Aggregate Statistics

Strictly zero-PII aggregate statistical datasets compiled by [Predator](https://www.predator.app/) ([Prince Technologies LLC](https://www.predator.app/about)) from **156 official U.S. state, District of Columbia, territorial, and federally recognized tribal public sex offender registries**.

> **Zero-PII & Non-FCRA Notice:** These datasets contain **aggregate jurisdiction-level counts, per-capita rates, field-completeness scores, and official `.gov` registry links only**. They never contain individual registrant names, mugshots, birth dates, or residential addresses. Published strictly for informational and public-safety research purposes; Predator and Prince Technologies LLC are not a Consumer Reporting Agency under the Fair Credit Reporting Act (FCRA).

## Live Canonical Endpoints

All files in `data/` are mirrored automatically every week from live canonical endpoints on `www.predator.app`:

| File | Live Endpoint | Rows | Description |
| :--- | :--- | ---: | :--- |
| [`data/us-states-registry-summary.csv`](./data/us-states-registry-summary.csv) | [`https://www.predator.app/data/us-states-registry-summary.csv`](https://www.predator.app/data/us-states-registry-summary.csv) | 51 | Active records, mapped counts, per-100k / per-10k rates, 0-100 Transparency Score, field completeness percentages, 30-day changes, and official agency URLs for all 50 states and D.C. |
| [`data/us-top-250-cities-density.csv`](./data/us-top-250-cities-density.csv) | [`https://www.predator.app/data/us-top-250-cities-density.csv`](https://www.predator.app/data/us-top-250-cities-density.csv) | 250 | Top 250 U.S. cities (2024 U.S. Census population >= 10,000) ranked by registered sex offenders per 10,000 residents. |
| [`data/us-official-registries-catalog.csv`](./data/us-official-registries-catalog.csv) | [`https://www.predator.app/data/us-official-registries-catalog.csv`](https://www.predator.app/data/us-official-registries-catalog.csv) | 156 | Complete catalog of 51 state/D.C., 5 territorial, and 100 tribal public registry portals with official URLs, sync cadences, and aggregate counts. |
| [`datapackage.json`](./datapackage.json) | [`https://www.predator.app/data/datapackage.json`](https://www.predator.app/data/datapackage.json) | - | Frictionless Data Package JSON manifest with live national snapshot totals, schema metadata, and license links. |

## Quickstart (Python / pandas)

```python
import pandas as pd

states = pd.read_csv("https://www.predator.app/data/us-states-registry-summary.csv")
print(
    states.sort_values("per_100k", ascending=False)[
        ["state_code", "state_name", "active_records", "per_100k", "transparency_score"]
    ].head(10)
)

cities = pd.read_csv("https://www.predator.app/data/us-top-250-cities-density.csv")
print(cities[["rank", "city", "state_code", "active_records", "per_10k"]].head(10))
```

## Methodology & Data Dictionary

Full statistical methodology, state disclosure caveats, and source attribution are published at:
- **Statistics Hub:** https://www.predator.app/stats
- **Methodology & Scoring Weights:** https://www.predator.app/methodology
- **Live Sources Directory (156 Portals):** https://www.predator.app/sources
- **Interactive Nationwide Map:** https://www.predator.app/map

### Key Definitions
- **Population Denominators:** U.S. Census Bureau Population Estimates Program (PEP) 2024 Vintage state and incorporated place estimates.
- **Counted vs. Mapped:** `active_records` counts every active public listing published by the jurisdiction. `mapped_records` counts only records with verified street- or block-level geocoded coordinates (excluding ZIP-only, transient, incarcerated, or statute-redacted records from street pins).
- **State Transparency Score (0-100):** Weighted composite across five objective public-field checks: 25% mugshot photo availability, 25% specific statutory offense description, 20% street/block-level geolocation precision, 15% formal risk tier disclosure, and 15% verification freshness (verified within the last 90 days).
- **Statutory Disclosure Differences:** Public totals reflect state law as much as underlying registration volume. States that publish broader Tier 1 records online report higher public counts per capita than states that restrict lower tiers from public websites.

## Citation

If you use these aggregate datasets in research, journalism, or analysis, please attribute Predator and link to the canonical statistics hub:

```text
Predator (Prince Technologies LLC). "U.S. Public Sex Offender Registry Aggregate Statistics."
Live dataset: https://www.predator.app/stats | Methodology: https://www.predator.app/methodology
License: CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)
```

## License

Aggregate statistical tables and metadata in this repository are released under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license. See [`LICENSE`](./LICENSE) for details. Underlying government registry records remain public records of their respective law enforcement agencies.
