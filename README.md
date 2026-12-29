# ACSA-FL Precision Agronomy

Reproducible benchmark and empirical diagnostic evaluation of agro-contextual asynchronous federated learning for precision agronomy using 12 NASA POWER stations (2022–2024).

## Reproducibility archive

The versioned source-and-results archive is provided as:

`ACSA_FL_Reproducibility_Archive_v1.0.0.zip`

It contains:
- Eight Jupyter notebooks covering the corrected benchmark, drift decomposition, detector calibration, synthetic feature-shift evaluation, multi-season validation, and calibration robustness.
- A NASA POWER retrieval script for the 12 station coordinates.
- Five-seed benchmark and ablation outputs.
- Drift-detection, event-level, station-level, bootstrap, and calibration result tables.
- Requirements, citation metadata, licence, checksums, and detailed reproduction notes.

## Quick start

1. Download and extract `ACSA_FL_Reproducibility_Archive_v1.0.0.zip`.
2. Read the archive's `README.md`.
3. Create a Python environment and install `requirements.txt`.
4. Run `python scripts/download_nasa_power.py` from the extracted archive root to retrieve the public NASA POWER series and create the station data manifest.
5. Execute the notebooks in the order documented in the archive README.

The raw NASA POWER station CSV files are retrieved by the script and are not included in the archive. Their source is the public NASA Langley Research Center POWER Daily Agroclimatology API.

## Interpretation boundaries

The 12 stations are geographically distributed data clients, not physical edge devices. Connectivity interruptions are simulated. Detector perturbations are synthetic feature-distribution changes, not observed crop disease or naturally occurring concept drift. Host-CPU profiling is not physical edge-device testing. The benchmark did not demonstrate an overall classification or communication-payload advantage for ACSA-FL over the federated baselines.

Please consult the archive README for the full experimental design, data provenance, execution order, dependencies, and limitations.

## Citation

A version-specific Zenodo DOI will be added after the GitHub release is archived through Zenodo. Until that DOI is issued, cite the GitHub repository and archive version `v1.0.0`; do not cite an unissued DOI.

## Licence

MIT. See the `LICENSE` file inside the reproducibility archive.
