# aegis-kaggle

Kaggle notebooks for AEGIS, built only from public data.

## Notebooks

- `notebooks/aegis-cve-ranking.ipynb`: ranks CVEs using CISA KEV (known exploited), FIRST EPSS (chance of exploitation in 30 days) and NVD CVSS (severity). Order: KEV-listed first, then EPSS (rounded to 2 decimals), then CVSS. Outputs a top 25 table as `aegis_top25.csv`.

## Running it on Kaggle

Import the notebook, turn **Internet on**, keep the accelerator at **None**, then run all cells. The NVD lookups take about 5 minutes because the public NVD API is rate-limited.
