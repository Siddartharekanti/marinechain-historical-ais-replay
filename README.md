# MarineChain Historical AIS Replay Reports

The historical AIS dataset used to evaluate the PQ-MarineChain maritime telemetry prototype, with a data dictionary and a validation notebook.

| Item | Value |
|---|---|
| Historical source | [AISStream](https://aisstream.io/) |
| Message window | 2026-11-26T10:32:51.264977Z to 2026-11-26T13:31:23.461379Z |
| Reports retained | 9,376 |
| Distinct MMSIs | 1,112 |
| Output columns | 20 |
| Record key | `mmsi` and `message_time_utc` |
| Historical CSV filename | `MarineChain_AIS_project_ready.csv` |
| Historical CSV SHA-256 | `669363d1a06590055eec55b96050baf10e02487ae291b427b342bd831ef3b1d2` |

## Files

- [Download the original project CSV](https://raw.githubusercontent.com/Siddartharekanti/marinechain-historical-ais-replay/main/MarineChain_AIS_project_ready.csv).
- [Data dictionary](data_dictionary.csv) gives the definitions, units, and availability conventions for the cleaned input.
- [Cleaning manifest](cleaning_manifest.json) records input and export checksums, row counts, and field provenance.
- [Dataset profile](dataset_profile.json) summarizes the schema and capture window.
- [Validation notebook](MarineChain_Historical_AIS_Validation.ipynb) checks the included CSV against the manifest and reports aggregate counts.

## Notebook validation results

The [executed notebook](MarineChain_Historical_AIS_Validation.ipynb) records the validation results for version 1.0.0. The CSV SHA-256 matched the manifest. The run confirmed **9,376 reports**, **1,112 distinct MMSIs**, **20 columns**, zero duplicate report keys, and zero blank output cells. The saved cells include message type and optional-field provenance counts.

## Run the notebook

Clone the repository or [download the ZIP](https://github.com/Siddartharekanti/marinechain-historical-ais-replay/archive/refs/heads/main.zip) and extract it. From that folder, open `MarineChain_Historical_AIS_Validation.ipynb` in Jupyter Notebook or JupyterLab and run all cells. The notebook reads the included CSV, manifest, profile, and data dictionary from the repository folder. It uses Python's standard library and requires no AISStream API key.
