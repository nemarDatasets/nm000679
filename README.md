[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000679-blue)](https://doi.org/10.82901/nemar.nm000679)

# Right Knee fNIRS MI Dataset

## Overview

BIDS-NIRS (`BIDS 1.10.0`, `DatasetType: raw`, SNIRF 1.1) conversion of all `22` raw continuous-wave fNIRS recordings across `22` participants (`sub-p001`..`sub-p022`) from `10.6084/m9.figshare.29983768.v1` (Version `1`, `CC-BY-4.0`), accompanying `10.3389/frobt.2025.1695169`.

- **Cohort and recordings (`22` participants, `22` SNIRF recordings):** Full conversion of all `22` raw right-knee motor-imagery (`task-motorimagery`) SNIRF recordings in the pinned Figshare deposit (`10.6084/m9.figshare.29983768.v1`), one per participant (`sub-p001`..`sub-p022`). The study (`https://doi.org/10.3389/frobt.2025.1695169`) describes `21` healthy adults and `1` participant with a right above-knee amputation. Acquired on a NIRx NIRSport2 system at `10.1725 Hz` across `8` sources and `8` detectors (`20` source-detector pairs measured at `760.0` nm and `850.0` nm = `40` `NIRSCWAMPLITUDE` channels per SNIRF file, `units: n/a`).
- **Task and events:** Per the paper, participants imagined knee flexion and extension following on-screen cues. The `trial_type` values `0`, `1` and `2` in `*_events.tsv` are the marker codes stored in the SNIRF files; the source does not explain them, so this conversion does not assign them task names. `sub-p001`..`sub-p020` have `13–15` stimulus events each in `*_events.tsv`; `sub-p021` and `sub-p022` have no `*_events.tsv` because their source SNIRF files contain no stimulus events.
- **Omitted upstream files:** Native NIRx `.zip` source archives, duplicate Homer `.nirs` and filtered derivative `.snirf` copies, `_probeInfo.mat` and `_lsl.tri` auxiliary files, and `.csv` tables remain available at `https://doi.org/10.6084/m9.figshare.29983768.v1`.

## Upstream data citation and published study

- **Upstream dataset (`SourceDatasets`):** Gilani, Hammad; Khan, Haroon; Minhas, Hamza Shabbir; Naseer, Noman; Mirtaheri, Peyman (2025). "Right Knee fNIRS MI Dataset". Figshare, Version 1, https://doi.org/10.6084/m9.figshare.29983768.v1 (`CC-BY-4.0`).
- **Published study (`ReferencesAndLinks`):** Khan, H., Minhas, H. S., Naseer, N., Nazeer, H., & Mirtaheri, P. (2025). *Open-access fNIRS dataset for motor imagery of lower-limb knee and ankle joint tasks*. *Frontiers in Robotics and AI*, https://doi.org/10.3389/frobt.2025.1695169.

## Licence and ethics status

- **Licence recorded for this deposit:** `CC-BY-4.0` (matching the upstream release `10.6084/m9.figshare.29983768.v1` Version `1`; see `LICENSE`).
- **Ethics approvals recorded in `dataset_description.json`:** `"Ethical approval for the study was granted by the Ethical Committee at Air University (Approval No. AU/EA/2021/03/003)."` and `"Ethical approval for the study was granted by the Ethical Committee at Air University (Approval No. AU/EA/2023/02/008)."` (see `10.3389/frobt.2025.1695169`).

## Directory layout

- `dataset_description.json`, `README.md`, `CHANGES`, `LICENSE`, `participants.tsv`, `participants.json`, `task-motorimagery_events.json`: BIDS root metadata, task event sidecars, and official `CC-BY-4.0` license text.
- `sub-p001` .. `sub-p022` (`22` participant folders, `sub-*/nirs/`): `22` `*_nirs.snirf` recordings (`40` channels at `10.17` Hz) and BIDS sidecars.
- `derivatives/neuralreport/`: automated quality-control derivative (`README.md`, `dataset_description.json`, `report.html`, `summary.json`).
- `derivatives/fnirs-montage/`: fsaverage-coregistered optode and channel geometry derivative (one montage for all 22 recordings, which use the same probe).
- `code/`: BIDS conversion and curation scripts.

## Privacy

All 22 SNIRF recordings (`sub-p001`..`sub-p022`) were written anew into fresh HDF5 files (`w` mode) with `nirs/metaDataTags/MeasurementDate` set to `1985-01-01` and `MeasurementTime` set to `00:00:00`, leaving zero residual acquisition date bytes anywhere in the files while preserving all signal data, stimulus markers, and probe geometry.
