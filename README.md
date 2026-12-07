# Retail Inventory & Stockout Forecaster

Replenishment teams choose a one-week order-up-to quantity for each of 20 UK online-retail SKUs.

**Release:** verified historical replay on real public data, not a live deployment. Open [the static dashboard](site/index.html) after cloning or serve it below. The [metrics](site/metrics.json) identify the training/test dates, baseline, evaluation, and source hashes. [Download the segment results](site/segments.csv).

## Run the project

```bash
python -m pip install -r requirements.txt
python run.py
python verify.py
python -m http.server 8000 --directory site
```

The pipeline downloads and caches source data on first use. Set `PORTFOLIO_DATA` to use an existing local cache. Run the last command and open localhost:8000, or build this repository's Docker image to host the published report.

## Data and evaluation

[UCI Online Retail; CC BY 4.0 per the dataset card.](https://archive.ics.uci.edu/dataset/352/online+retail) Raw data is downloaded at runtime and not republished here. Model is histogram gradient boosting. The training-to-test split is chronological; tuning was not performed on the test set.

* 2010–2011 UK online sales, not multiple brick-and-mortar stores. Transaction units are a sales proxy for demand; observed stockouts and on-hand inventory are unavailable.
* Top SKUs chosen from training only. Cancelled lines and nonpositive quantities are excluded; missing complete weeks are zero sales. The cutoff is 5 September 2011.
* Scenario: order up to forecast plus the training-only 80th percentile positive residual buffer. Penalise observed short units 4:1 versus surplus. No inventory carryover, carrying costs, or vendor delay. This is not achieved stockout savings.

## Decision

Keep the four-week seasonal baseline for replenishment. On 260 held-out SKU-weeks, boosting had slightly lower MAE (239.7 vs 246.3 units), but was worse on peak F1 and the predeclared 4:1 shortage cost: 148,730 vs 140,893 scenario penalty units. The block-bootstrap MAE difference interval crosses zero. The decision replay shows the candidate model, not an approved reorder policy.

## Monitoring and limits

Watch missing or duplicate timestamps, missing features, and changes in the scoring population. When outcomes arrive, track performance by month and operating segment against the baseline. Use a prospective replay before replacing the reference with the learned model. The reports do not execute operational actions.

## Repository contents

- `ingest.py`: source retrieval, validation and feature input preparation.
- `run.py`: model training, baseline, holdout scoring and report generation.
- `site/`: versioned report, aggregates and held-out metrics.
- `verify.py`: output contract and chronology checks; can run without external data.
- `Dockerfile`: optionally serve the static report in a container.
