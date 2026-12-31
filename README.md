# MarineChain Historical AIS Replay Reports

Documentation for the historical AISStream input used to evaluate the PQ-MarineChain maritime telemetry prototype.

| Item | Value |
|---|---|
| Historical source | AISStream |
| Message window | 2026-11-26T10:32:51.264977Z to 2026-11-26T13:31:23.461379Z |
| Reports retained | 9,376 |
| Distinct MMSIs | 1,112 |
| Output columns | 20 |
| Record key | `mmsi` and `message_time_utc` |
| Historical CSV filename | `MarineChain_AIS_project_ready.csv` |
| Historical CSV SHA-256 | `669363d1a06590055eec55b96050baf10e02487ae291b427b342bd831ef3b1d2` |

## Files

- [Data dictionary](data_dictionary.csv) gives the definitions, units, and availability conventions for the cleaned input.
- [Cleaning manifest](cleaning_manifest.json) records input and export checksums, row counts, and field provenance.
- [Dataset profile](dataset_profile.json) summarizes the schema and capture window.
- [Validation notebook](MarineChain_Historical_AIS_Validation.ipynb) checks the manifest and reports aggregate counts when run with an authorized local copy of the historical CSV.

## Notebook validation results

The [executed notebook](MarineChain_Historical_AIS_Validation.ipynb) records the validation results for version 1.0.0. The CSV SHA-256 matched the manifest. The run confirmed **9,376 reports**, **1,112 distinct MMSIs**, **20 columns**, zero duplicate report keys, and zero blank output cells. The saved cells include message type and optional-field provenance counts.

## Data availability

The historical AISStream CSV is kept locally while redistribution permission is unverified. This repository contains documentation and validation code. The historical capture is required to reproduce the paper's replay input exactly.
