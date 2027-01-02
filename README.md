# What laboratories charge for a test: 624 printed prices of 175 labs

> **New (Jan 2027): External University Core vs. Commercial CRO Comparator (966 US & EU Facilities, 44 Assays).** Filter by Accepts companies, University cores vs. CROs, lowest price, and turnaround at [labweave.co/labs/compare](https://labweave.co/labs/compare?utm_source=github&utm_medium=readme&utm_campaign=core_cro_shortlist_jan2027), or grab the free 3-facility Core+CRO Excel RFQ sample (optional $29 full 44-assay workbook) at [labweave.co/labs/compare/shortlist](https://labweave.co/labs/compare/shortlist?utm_source=github&utm_medium=readme&utm_campaign=core_cro_shortlist_jan2027).

Most laboratories quote on request. Some print their prices, each on its own page and in its own words. This dataset puts them side by side: tests of food, supplements, cosmetics, toys, medical devices, drug candidates, metals and other materials, electronics, water, soil and buildings, and the yearly checks of a lab's own pipettes, balances and hoods.

**Prices read: 2026-12-27** · 624 prices · 175 laboratories · 16 countries

| File | What it holds |
|---|---|
| [`data/prices.csv`](data/prices.csv) / [`json`](data/prices.json) | One row per price: field, test, lab, city, country, the lab's own name for the service, what it covers, price, currency, unit, who gets it, whether it counts in the range, method, turnaround, what comes on top, and a link to the lab's own page |
| [`data/tests.csv`](data/tests.csv) / [`json`](data/tests.json) | One row per test: how many labs, and the lowest and highest price in the US, the euro countries and the UK, with the middle where five labs or more print one |
| [`data/fcc-labs.csv`](data/fcc-labs.csv) / [`json`](data/fcc-labs.json) | The 106 labs in the US whose tests of electronics the FCC accepts, with city, state, who accredits them and until when, from the FCC's own register. [By state, on one page](https://labweave.co/labs/testing/fcc-labs) |

## Every test

The middle price is bold, with the range behind it. Where fewer than five labs print a price there is only the range.

| Test | Labs | United States | Euro countries | United Kingdom |
|---|---|---|---|---|
| [Heavy metals in food and supplements](https://labweave.co/labs/testing/food-heavy-metals) | 6 | $90 to $160 | €90 |  |
| [Microbial panel for food and supplements](https://labweave.co/labs/testing/food-microbial-panel) | 11 | $65 to $110 | €170 to €190 | £42.74 |
| [Salmonella and Listeria tests](https://labweave.co/labs/testing/food-pathogens) | 10 | **$50** ($27 to $70.94) | €15.96 to €24.20 | £19.86 |
| [Nutrition label analysis](https://labweave.co/labs/testing/nutrition-label) | 12 | $170 to $1,100 | €380 |  |
| [Potency test for vitamins and active ingredients](https://labweave.co/labs/testing/vitamin-potency) | 3 | $130 to $198 | €100 to €180 |  |
| [Pesticide residue test](https://labweave.co/labs/testing/pesticide-residues) | 6 | $120 to $400 | €250 |  |
| [Food allergen and gluten test](https://labweave.co/labs/testing/food-allergens) | 5 | $80 to $90 | €90 |  |
| [Shelf life study](https://labweave.co/labs/testing/shelf-life-study) | 3 | $600 to $4,000 | €500 to €4,000 |  |
| [Process authority letter](https://labweave.co/labs/testing/process-authority) | 13 | **$150** ($75 to $300) |  |  |
| [Pet food guaranteed analysis](https://labweave.co/labs/testing/pet-food-analysis) | 9 | **$50** ($16 to $170) | €99 |  |
| [Water activity and pH test](https://labweave.co/labs/testing/water-activity) | 10 | **$30** ($10 to $100) |  |  |
| [Mycotoxin test](https://labweave.co/labs/testing/mycotoxins) | 5 | $15.50 to $50 | €95 |  |
| [Preservative challenge test](https://labweave.co/labs/testing/preservative-challenge) | 6 | $561 to $1,600 | €200 to €784 |  |
| [Microbial limits test for cosmetics](https://labweave.co/labs/testing/cosmetic-microbial) | 6 | $41 to $700 | €30 to €105 |  |
| [Cosmetic product safety report (CPSR)](https://labweave.co/labs/testing/cosmetic-safety-report) | 3 |  | €150 to €400 | £220 |
| [Toy and children's product test](https://labweave.co/labs/testing/toy-and-childrens-product) | 3 |  | €650 |  |
| [RoHS and REACH test](https://labweave.co/labs/testing/rohs-reach) | 3 |  |  | £49 to £65 |
| [Endotoxin test (LAL)](https://labweave.co/labs/testing/endotoxin) | 8 | **$175** ($135 to $350) | €395 |  |
| [Sterility test (USP <71>)](https://labweave.co/labs/testing/sterility) | 6 | **$199** ($120 to $300) | €799 |  |
| [Bioburden test (ISO 11737-1)](https://labweave.co/labs/testing/bioburden) | 4 | $160 to $300 | €990 |  |
| [Elemental impurities test (USP <232>)](https://labweave.co/labs/testing/elemental-impurities) | 5 | $120 to $275 | €656 |  |
| [Mycoplasma test](https://labweave.co/labs/testing/mycoplasma) | 4 | $34 to $70 | €70.29 |  |
| [ADME panel](https://labweave.co/labs/testing/adme-panel) | 1 | $199 |  |  |
| [Solubility test for a compound](https://labweave.co/labs/testing/solubility) | 4 | $100 to $120 | €210 to €220.35 |  |
| [Microsomal stability test](https://labweave.co/labs/testing/metabolic-stability) | 4 | $120 to $1,425 | €279.74 to €2,400 |  |
| [Permeability test (Caco-2 or PAMPA)](https://labweave.co/labs/testing/permeability) | 2 |  | €3,700 |  |
| [CYP inhibition test](https://labweave.co/labs/testing/cyp-inhibition) | 1 |  | €800 |  |
| [hERG test](https://labweave.co/labs/testing/herg) | 1 |  | €376.99 |  |
| [Method to measure a new drug in blood](https://labweave.co/labs/testing/pk-method) | 7 | $3,000 to $15,000 | €2,600 |  |
| [Drug level in blood or plasma (LC-MS/MS)](https://labweave.co/labs/testing/drug-in-blood) | 11 | **$60** ($30 to $155) | €50 to €102.64 |  |
| [PK study in mice or rats](https://labweave.co/labs/testing/pk-study) | 2 | $257 |  |  |
| [PFAS water test](https://labweave.co/labs/testing/pfas-water) | 8 | **$361.50** ($295 to $549) | €175 |  |
| [Well water test](https://labweave.co/labs/testing/well-water-panel) | 7 | $70 to $146 |  | £69.90 |
| [Lead in water test](https://labweave.co/labs/testing/lead-water) | 10 | **$35** ($20 to $59) | €55 | £30 |
| [Bacteria test for water (coliform, E. coli)](https://labweave.co/labs/testing/coliform-water) | 16 | **$33** ($14 to $45) | €9.50 | £82.68 |
| [Legionella test](https://labweave.co/labs/testing/legionella) | 7 | $130 to $197 | €11.50 | £82.68 |
| [Soil test for farms and gardens](https://labweave.co/labs/testing/soil-nutrients) | 8 | **$15** ($8 to $30) | €12.10 | £43 |
| [Heavy metals in soil test](https://labweave.co/labs/testing/soil-heavy-metals) | 11 | **$67.50** ($21 to $210) |  | £39 to £89.17 |
| [PFAS soil test](https://labweave.co/labs/testing/pfas-soil) | 3 | $550 to $606.34 | €260 to €330 |  |
| [Asbestos test](https://labweave.co/labs/testing/asbestos) | 6 | $48 | €49.34 to €145 | £30 to £49.95 |
| [Mold test](https://labweave.co/labs/testing/mold) | 5 | $42 to $62 | €50 |  |
| [Wastewater test](https://labweave.co/labs/testing/wastewater) | 12 | **$25** ($16.79 to $48) | €18.50 | £4.50 |
| [Tensile test](https://labweave.co/labs/testing/tensile-test) | 13 | **$103.72** ($50 to $500) | **€93** (€35 to €210) |  |
| [Compression and bending test](https://labweave.co/labs/testing/compression-flexural) | 6 | $50 to $187 | €30.30 to €210 |  |
| [Hardness test](https://labweave.co/labs/testing/hardness-test) | 11 | **$80** ($20 to $250) | **€42.50** (€15.30 to €135) |  |
| [Impact test (Charpy or Izod)](https://labweave.co/labs/testing/impact-test) | 11 | $150 to $175 | **€60.60** (€30 to €150) |  |
| [Metallography](https://labweave.co/labs/testing/metallography) | 6 | $45 to $100 | €55 to €93.40 |  |
| [Salt spray test](https://labweave.co/labs/testing/corrosion-test) | 3 | $30 | €105 to €125 |  |
| [Electron microscope pictures with elements (SEM-EDS)](https://labweave.co/labs/testing/sem-eds) | 4 | $80 to $500 | €330 |  |
| [X-ray diffraction (XRD)](https://labweave.co/labs/testing/xrd-analysis) | 10 | **$150** ($50 to $400) | €64.40 |  |
| [Thermal analysis (DSC or TGA)](https://labweave.co/labs/testing/dsc-tga) | 11 | **$282.50** ($100 to $500) | €125 to €267 |  |
| [FTIR identification](https://labweave.co/labs/testing/ftir-identification) | 12 | **$237.50** ($30 to $500) | €170 to €330 | £25 |
| [Elemental analysis (CHN)](https://labweave.co/labs/testing/elemental-chn) | 10 | **$43** ($36.34 to $103) | €21 to €175 |  |
| [Elements in a metal or material (ICP, OES or XRF)](https://labweave.co/labs/testing/icp-metals-material) | 11 | **$128.82** ($45 to $250) | €121 to €270 | £20 |
| [Surface area and pores (BET)](https://labweave.co/labs/testing/bet-surface-area) | 8 | **$335** ($135 to $476.13) | €40 to €119 |  |
| [Particle size test](https://labweave.co/labs/testing/particle-size) | 9 | **$188** ($108 to $500) | €20 |  |
| [Molecular weight of a plastic (GPC)](https://labweave.co/labs/testing/gpc-molecular-weight) | 6 | $140 to $400 | €669 |  |
| [EMC test (FCC Part 15, CE)](https://labweave.co/labs/testing/emc-test) | 6 | $1,500 to $5,000 |  | £2,800 |
| [FCC ID and radio certification](https://labweave.co/labs/testing/radio-certification) | 3 | $7,900 to $12,000 |  | £5,000 |
| [Electrical safety test (UL, ETL, CE)](https://labweave.co/labs/testing/electrical-safety-test) | 1 |  |  | £238 |
| [Pipette calibration](https://labweave.co/labs/testing/pipette-calibration) | 3 | $22 to $25 | €58 |  |
| [Balance calibration](https://labweave.co/labs/testing/balance-calibration) | 1 | $200 |  |  |
| [Fume hood certification](https://labweave.co/labs/testing/fume-hood-certification) | 1 | $225 |  |  |

## How it was made

- We read the labs' own pages and price lists. A price is in the list only while its exact words stand on that page.
- For the range of a test each lab counts once, with the lowest price it prints for it.
- `for` says who gets the price. `in_range` is "no" for a price only universities get, and for one that buys another size of the test, such as one metal alone where the others measure four.
- `price_to` is filled when the lab prints a range of its own.
- Prices are before tax and postage. `on_top` holds what the lab adds.

## What it can't tell you

- It isn't the whole market. Labs that print a price are often public, small, or sell to people at home. Large commercial labs mostly don't.
- Two prices for one test can buy different things: another method, more substances, another limit.
- A price can change the day after we read it. The lab's page decides.

A price that looks wrong is worth an issue here.

## Cite and license

Labweave. *What laboratories charge for a test: printed prices* [Data set]. Zenodo. [https://doi.org/10.5281/zenodo.25586931](https://doi.org/10.5281/zenodo.25586931)

The compiled data and this README are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Labweave is not connected to the laboratories in it.


## Commercial materials analysis and characterization labs (Q1 2027)

Compare 46 US and European commercial laboratories across 11 materials testing modalities (SEM/TEM, XRD, XPS, NMR, DSC/TGA, ICP-MS/CHN, E&L, polymer, metallurgical, failure analysis, and stable isotopes) using our companion CC BY 4.0 dataset and offline Excel quote comparison workbook:

- GitHub repository & Excel workbook: https://github.com/founden-bot/materials-analysis-labs
- Zenodo permanent DOI: https://doi.org/10.5281/zenodo.25740388
- Live Labweave comparison & quote requests: https://labweave.co/labs/commercial/materials-testing?utm_source=github&utm_medium=dataset&utm_campaign=materials_q1_2027

## Companion 2027 US Home & Environmental Testing Open Data

- **US Certified Well-Water Labs (49 States, 1,475 Commercial Labs, Zenodo DOI `10.5281/zenodo.25785522`):** https://github.com/founden-bot/us-well-water-testing-labs | [Searchable Directory](https://labweave.co/labs/well-water?utm_source=github&utm_medium=dataset&utm_campaign=home-testing-2027)
- **2027 US Home Environmental Testing Open Data (Radon 51 states + 79 counties, Soil 32 states, ERMI/HERTSMI-2 mold DNA, Zenodo DOI `10.5281/zenodo.25801376`):** https://github.com/founden-bot/us-home-environmental-testing-data
- **Interactive Tools:** [Free Radon Kits by State](https://labweave.co/labs/radon?utm_source=github&utm_medium=dataset&utm_campaign=home-testing-2027) | [Free ERMI & HERTSMI-2 Calculator](https://labweave.co/labs/testing/ermi-calculator?utm_source=github&utm_medium=dataset&utm_campaign=home-testing-2027) | [University Soil Lab Fees](https://labweave.co/blog/soil-test-cost?utm_source=github&utm_medium=dataset&utm_campaign=home-testing-2027) | [RO Rejection % Calculator](https://labweave.co/labs/ro-rejection-calculator?utm_source=github&utm_medium=dataset&utm_campaign=home-testing-2027)

## Related Q1 2027 Biotech Founder Dataset: Shared Wet-Lab Bench Rent (140 US & EU Incubators)

- **Open Dataset (CC BY 4.0 CSV & JSON):** [Zenodo DOI 10.5281/zenodo.25825373](https://doi.org/10.5281/zenodo.25825373) · [Interactive Cluster Benchmark (GitHub Pages)](https://founden-bot.github.io/labweave-mcp/q1-2027-biotech-wet-lab-space.html)
- **Live 140-Facility Shared Wet-Lab Directory:** [labweave.co/labs/space](https://labweave.co/labs/space?utm_source=github&utm_medium=readme&utm_campaign=q1_2027_biotech_space)
- **Compare Rent vs. Outsourcing ($29 Verified Facility Shortlist .xlsx + Free 3-Lab Core/CRO Sample):** [labweave.co/labs/compare/shortlist](https://labweave.co/labs/compare/shortlist?utm_source=github&utm_medium=readme&utm_campaign=q1_2027_biotech_space)

## Q1 2027 Companion Benchmarks & Interactive Tools (Labweave)
- **Full Q1 2027 Biotech Commercial Labs (385), Core Rates (3,931), LIMS Contracts (289), and Preclinical Safety CSVs + Python Quote Benchmarker:** https://founden-bot.github.io/biotech-lab-rates-2027/ ([GitHub repo](https://github.com/founden-bot/biotech-lab-rates-2027))
- **Interactive Commercial Lab & Core Facility Excel Shortlist Builder (free 3-lab sample):** https://labweave.co/labs/compare/shortlist
- **LIMS & Lab Software Public Contract Benchmark (260 US + 29 EU public awards, median $26,262/yr):** https://labweave.co/labs/software
- **Keyless Remote MCP Endpoint (Claude, Cursor, scientific agents):** `https://labweave.co/api/mcp`
