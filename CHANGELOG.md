# CHANGELOG

All notable changes to MedallionX are documented here.

---

## [2.4.1] - 2026-04-18

- Patched the mark-to-market recalculation loop that was double-counting NYC auction events when a medallion had been relisted within the same 30-day window (#1337)
- Fixed rideshare saturation weighting for Chicago and Philadelphia metro zones — the normalization factor was way off and it was making some portfolios look worse than they actually are (or better, depending on your outlook)
- Minor fixes

---

## [2.4.0] - 2026-03-03

- Added support for pulling Boston and Minneapolis city licensing records directly from their respective municipal APIs; you no longer have to upload the CSVs by hand every quarter (#892)
- Distressed loan aging buckets now break out at 90/180/270 days instead of the old 60/120 which frankly made no sense given how slowly regulators move on these
- Overhauled the regulator export format to match the updated NCUA call report fields — took longer than expected because the field names changed silently sometime last fall and nobody told anyone
- Performance improvements

---

## [2.3.2] - 2025-11-14

- Emergency patch for the auction feed parser breaking on malformed lot records from the LA County Sheriff sales (#441); was throwing a silent null that corrupted the portfolio-level rollup
- Tightened the confidence interval display on valuation reports so it stops showing false precision on thin auction markets (looking at you, Providence)

---

## [2.3.0] - 2025-08-29

- Big refactor of the collateral degradation model — rideshare market saturation now feeds into the medallion value decay curve in a way that actually reflects what's happening on the ground instead of the old linear approximation I was embarrassed by
- Added a portfolio stress-test view that lets you run scenarios against a custom rideshare penetration rate; useful if you want to show examiners you've actually thought about downside risk
- Upgraded auction data ingestion to handle the new feed format from the two major medallion auctioneers; the old scraper was fragile and I kept getting paged about it at bad times
- Misc UI cleanup and label fixes throughout the valuation dashboard