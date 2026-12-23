# aegis-kaggle

Small Kaggle notebooks for AEGIS, built only from public data.

## What it does

`notebooks/aegis-cve-ranking.ipynb` ranks CVEs so you know what to patch first. It joins three public sources on the CVE id:

- **CISA KEV:** CVEs that attackers are known to exploit in the wild.
- **FIRST EPSS:** the chance that a CVE is exploited in the next 30 days.
- **NVD CVSS:** how severe the CVE is (base score).

The order is simple and explained:

1. Known exploited (in KEV) comes first.
2. Then the higher EPSS score, rounded to two decimals so near-equal scores count as a tie.
3. Then the higher CVSS score.

It prints a top 25 table and saves it as `aegis_top25.csv`.

## How to run it

1. On Kaggle, create a notebook and use **File > Import Notebook** with `notebooks/aegis-cve-ranking.ipynb`.
2. In the session options, turn **Internet on** and keep the accelerator at **None** (no GPU needed).
3. Run all cells. The NVD lookups take about 5 minutes, because the public NVD API allows only a few calls per 30 seconds without an API key.

It also runs in any Python 3 environment with `pandas` and `requests`. Change the output path in step 5 if you're not on Kaggle.

## What I learned

- **EPSS bunches up at the top.** In the first run (Dec 2026), every one of the top 25 KEV CVEs had an EPSS score of about 0.99999. So EPSS stops telling them apart, and CVSS ends up deciding the order. The result leans toward older, well-known CVEs like Log4Shell. A next version could weigh how recently a CVE was added to KEV, or whether it's known to be used in ransomware.
- **A severity score alone isn't a priority.** Plenty of 9.8 CVSS issues are never exploited. Starting from "is it exploited?" cuts the list down fast.
- **The NVD API is the slow part.** Looking up CVSS only for the top candidates keeps the run to a few minutes.
- **It doesn't know your environment.** There's no asset inventory or internet-exposure data here yet, which is what a real priority list needs next.

## Data sources and credits

- This product uses data from the NVD API but is not endorsed or certified by the NVD. https://nvd.nist.gov
- EPSS scores are provided by FIRST, the Forum of Incident Response and Security Teams. https://www.first.org/epss
- Known Exploited Vulnerabilities Catalog from CISA. https://www.cisa.gov/known-exploited-vulnerabilities-catalog

## License

MIT. See `LICENSE`.
