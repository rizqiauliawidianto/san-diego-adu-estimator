# San Diego ADU Cost, Financing & Rental ROI Estimator

![San Diego ADU Estimator Preview](preview.png)

Interactive cost, financing, and rental cash-flow calculator built as a concept prototype for **West Coast Building & Design** (San Diego, CA), benchmarked against leading California ADU planning tools (`SnapADU`, `Lumen Mortgage`, `CA-ADU`, `Villa Homes`) and calibrated to West Coast's published floor plans (`Friant 579 sq ft`, `Ceja 800 sq ft`, `Cebulski 1,123 sq ft`, `Carol Companion 1,197 sq ft`).

**Live interactive demo:** [rizqiauliawidianto.github.io/san-diego-adu-estimator](https://rizqiauliawidianto.github.io/san-diego-adu-estimator/)

## Features

- **Turnkey Cost & Lot Condition Modeling:** Adjusts build range across Garage Conversion, Attached ADU, Detached Backyard ADU, and 2-Story / Over Garage builds (`350-1,200 sq ft`), 3 finish tiers, Flat vs. Sloped/Hillside lot prep, and stacked visual cost allocation.
- **California `< 750 sq ft` Impact Fee Check:** Highlights California Gov. Code 66324 development impact fee exemption below `750 sq ft` and estimates proportional San Diego fees above `750 sq ft`.
- **Cash vs. HELOC vs. 30-Yr Loan Cash Flow:** Models monthly debt service, 5% vacancy, ~1% maintenance/insurance, and California Prop 13 supplemental property tax (~1.1% on ADU build cost only) alongside San Diego area rent presets (`Coastal`, `North Park / Central`, `East / South Bay`) and estimated equity lift.
- **Lead-Ready Handoff:** One-click pre-filled email inquiry (`mailto:`), clipboard project brief, and print-ready PDF summary (`@media print`).

## Run locally

Zero dependencies and no build step required. Open `index.html` directly or serve locally:

```bash
python -m http.server 8080
```

## License

[MIT](LICENSE)
