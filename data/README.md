# Data setup

Run from the repository root. Create `data/local/` for your input files. Git ignores this directory and the generated `runs/` directory.

## CRSP monthly stock file

1. Sign in to WRDS with access to CRSP. Open **Get Data → CRSP → Annual Update → Stock - Version 2 (CIZ) → Monthly Stock File**. [WRDS CIZ guide](https://wrds-www.wharton.upenn.edu/documents/2084/Webinar.pdf)
2. Request the full security universe from **1990-01-01 through 2025-12-31**. The notebook selects the monthly universe from the export.
3. Export as CSV with `YYYY-MM-DD` dates. Keep these column names in the header.

| Column | Contents |
| --- | --- |
| `PERMNO` | CRSP permanent security identifier |
| `PERMCO` | CRSP permanent company identifier |
| `MthCalDt` | Monthly calendar date |
| `MthPrc` | Monthly price |
| `MthRet` | Monthly total return as a decimal |
| `ShrOut` | Shares outstanding, in thousands |

Save the CSV as `data/local/crsp_monthly.csv`. CRSP is available through institutional access. Store downloaded records and stock-level files derived from them locally. [WRDS data policy](https://wrds-www.wharton.upenn.edu/pages/about/data-download-and-analysis-policy/)

## Open Source Asset Pricing firm characteristics

Download **Firm Level Characteristics / Predictors.parquet** from the **Data-Release-2026.10** branch and save it as `data/local/osap_predictors.parquet`. On its first run, the notebook filters the release to the largest 500 eligible names in each month and caches the subset as `data/local/osap_top500.parquet`. If that cache already exists, the notebook uses it directly. Delete the cache before starting a new run with a different source release or CRSP export. [OSAP 2026.10 release file](https://huggingface.co/datasets/OpenSourceAP/CrossSection/resolve/Data-Release-2026.10/Firm%20Level%20Characteristics/Predictors.parquet)

The notebook joins signals using `permno` and `yyyymm`. OSAP defines `yyyymm` as the month-end at which the signal is available for use. A different WRDS extract or OSAP revision can change the results. [OSAP date conventions](https://www.openassetpricing.com/faq/)

Andrew Y. Chen and Tom Zimmermann, *Open Source Cross-Sectional Asset Pricing*, Critical Finance Review, 11(2), 207–264, 2022. [Data paper](https://doi.org/10.1561/104.00000112)
