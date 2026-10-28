# datacenter-waste-heat-sweden
Estimating how much district heating demand Swedish data centers’ waste heat could cover, and which sites are worth pursuing. Hyper Island Individual Project 2026.

# Data-center waste heat for district heating in Hässleholm

How much of a planned data center's waste heat could Hässleholm's district
heating network actually use across the seasons, and how large a recovery
system would make sense? Individual project, Hyper Island Data Analyst
programme, 2026.

## Data sources

### District heating use, Hässleholm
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

## Reproduce
Raw data is not committed. Download TAB3654 from the link above, unzip it
into `data/raw/`, and run the notebook.
