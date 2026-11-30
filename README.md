# Data center waste heat in Hässleholm

How much of a planned data center's waste heat can Hässleholm's district heating network
actually use across the year, and how big a heat recovery system is worth building?

Individual project, Hyper Island Data Analyst programme (DA27), December 2026.

## Key results

- Less than a tenth of the data center's heat can be used: the network has room for it
  on about 256 days a year, and almost none from June to September, when the waste
  incineration plant covers demand.
- If Hässleholm Miljö builds, 15–20 MW built as modules is the useful range; 15 MW is the
  practical choice. One single large unit delivers less heat than a smaller one.
- At today's energy tax, the heat pump costs about 41 SEK more per MWh than the wood chips
  it replaces. At the EU minimum tax it would save about 77 SEK per MWh.
- Recommendation: don't invest under today's conditions, but keep the option open.

## Repository structure

- `notebooks/01_explore_scb.ipynb`: SCB district heating use for Hässleholm municipality
- `notebooks/02_seasonal_profile.ipynb`: daily demand model, heat pump sizing,
  sensitivity, costs and the report charts
- `notebooks/03_energiforetagen.ipynb`: deliveries per network, Hässleholm's share
- `data/processed/`: cleaned data, model outputs and charts
- `data/raw/`: not committed (see Data sources for how to download)

## How to run

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Download the raw files listed under Data sources into `data/raw/`, then run the notebooks
in order (01, 03, 02). Notebook 02 downloads SMHI temperatures directly from the SMHI API.

## Method and assumptions

- Demand: HMAB produced heat × 91% (Hässleholm network share), about 210 GWh/year;
  20% base load, the rest spread by heating degree days (base 17 °C).
- The waste incineration plant runs first at about 13 MW.
- Data center: 150 MW grid connection, PUE 1.2, 60% utilisation, 80% heat recovered,
  heat pump COP 3.0 (checked with Falu Energi & Vatten).
- Operating rules: minimum load 80% for one unit, 40% for modules; off on the 10 coldest
  days a year.
- Costs: energy tax 36 öre/kWh (2026), SE4 electricity 0.86 SEK/kWh (Oct 2025–May 2026),
  wood chips 366 SEK/MWh (Q2 2026).

All figures are assumptions or public data; see the report for limitations.

## Data sources

### District heating use, Hässleholm (SCB)
- **Source:** SCB (Statistics Sweden), Kommunal och regional energistatistik,
  table TAB3654: *Slutanvändning (MWh), efter län och kommun,
  förbrukarkategori samt bränsletyp. År 2009–2024*
- **Link:** [SCB Statistikdatabasen, TAB3654](https://www.statistikdatabasen.scb.se/pxweb/sv/ssd/START__EN__EN0203__EN0203A/SlutAnvSektor/)
  (direct CSV: [TAB3654_sv.zip](https://www.statistikdatabasen.scb.se/Resources/PX/bulk/ssd/sv/TAB3654_sv.zip))
- **Table last updated by SCB:** 6 March 2026
- **Downloaded:** 28 October 2026 (full table as CSV)
- **Unit:** MWh per year

**Processing** (`notebooks/01_explore_scb.ipynb`):
- File encoding is Latin-1, not UTF-8.
- Filtered to region `1293 Hässleholm` and fuel type `fjärrvärme`
  (district heating).
- Consumer categories translated to English.
- Columns that are zero in every year are dropped (holiday homes, transport,
  agriculture/forestry/fishing).
- Output: `data/processed/hassleholm_district_heating_use_mwh.csv`

**Known limitations:**
- SCB marks some values as confidential (`..`). These are kept as missing
  values, not estimated. The total is missing for 2014, 2019 and 2023.
- Annual figures are not weather-corrected, so warm years (e.g. 2020) show
  lower demand.

### Heat produced and sold (HMAB annual reports)
- **Source:** Hässleholm Miljö AB, annual reports 2020–2025 (figures for 2019–2025).
- **Processing:** typed in by hand with report name and page number for each value.
- **Output:** `data/processed/hmab_annual_reports.csv`

### Deliveries per network (Energiföretagen)
- **Source:** Energiföretagen, *Fjärrvärmeleveranser per ort 1996–2025*, sheet
  "Leveranser per nät" (`fjarrvarmeleveranser-per-ort-1996-2025.xlsx`).
- **Processing** (`notebooks/03_energiforetagen.ipynb`): filtered to the five networks
  in Hässleholm municipality; the Hässleholm network is 90.6–91.5% of HMAB's deliveries.
- **Output:** `data/processed/energiforetagen_deliveries_gwh.csv`

### Daily temperatures (SMHI)
- **Source:** SMHI open data API, parameter 2 (daily mean temperature), station
  Osby (63220), corrected archive, 2009–2024: 5,844 days, no gaps.
- Downloaded directly in `notebooks/02_seasonal_profile.ipynb`.

### Prices and tax
- Energy tax on electricity 2026: Skatteverket.
- Wood chips to district heating plants, Q2 2026: Energimyndigheten.
- SE4 spot prices, October 2025 – May 2026: elen.nu (monthly averages).