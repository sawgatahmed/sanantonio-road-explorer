# San Antonio Road Explorer

Interactive map of the NCHRP Research Report 855 Expanded Functional Classification of public streets in
San Antonio, Texas (2025 pilot). Filter roads by matrix cell (roadway type × context), confidence, review flag,
existing TxDOT class or road name; click a road for its classification, the reasons behind it and its crash counts.

- `index.html` – the explorer (no build step, no external map tiles)
- `segments.json` – 46,106 segments, EPSG:2278 feet relative to the city-limit origin, simplified to 3 ft for display
- `boundary.json` – city limit
- `crashes.json` – TxDOT CRIS crashes 2017–2025 in and within 250 ft of the city limit:
  - `rows`: points for fatal (K) and incapacitating-injury (A) crashes only, with year, severity, collision type and
    the linked road segment
  - `agg`: counts of all geocoded crashes by linked segment × year × severity × collision group
  - no crash IDs, dates, times, narratives, person or vehicle data

Data: TxDOT 2025 Roadway Inventory; City of San Antonio GIS (streets, Major Thoroughfare Plan, sidewalks);
Bexar Appraisal District parcels (land use); Microsoft Global ML Building Footprints; VIA bus stops; 2020 Census and
LEHD LODES 2022; classification by this study. Study codes such as S3 are for convenience and are not official NCHRP
codes. Agreement with existing classifications is not accuracy. Crash rates are per mile per year, not per
vehicle-mile. Regenerate the data with `05_Code/12_explorer_data.py` in the project.
