# Right Knee fNIRS MI Dataset

## Overview

BIDS-NIRS (`BIDS 1.10.0`, `DatasetType: raw`, SNIRF 1.1) conversion of `12` continuous-wave fNIRS recording(s) across `12` participant(s) (`0.6087` hours) from `10.6084/m9.figshare.29983768.v1` (Version `1`, `CC-BY-4.0`), accompanying `10.3389/frobt.2025.1695169`.

- **Cohort and recordings (`12` participant(s), `12` SNIRF recording(s), `0.6087` hours):** Converts all `12` raw continuous-wave `right-knee (`Right Knee`)` motor-imagery (`task-motorimagery`) fNIRS recordings from the pinned Figshare deposit (`10.6084/m9.figshare.29983768.v1`), representing the `12`-participant `right-knee (`Right Knee`)` release subset of the `22`-participant multi-joint cohort (`21` healthy adults plus `1` participant with a right above-knee amputation) described in `https://doi.org/10.3389/frobt.2025.1695169`. Acquired on a NIRx NIRSport2 system at `10.1725 Hz (10.17 Hz)` across `8` sources and `8` detectors (`20` source-detector pairs measured at `760.0` nm and `850.0` nm = `40` `NIRSCWAMPLITUDE` channels per SNIRF file, `units: n/a`). SNIRF `MeasurementDate` tags are set to `unknown` across all 12 BIDS SNIRF files (matching CHANGES 1.0.15). Includes `derivatives/fnirs-montage/` and a 4-file regular-Git `derivatives/neuralreport/` quality-control summary. NeuralReport QC (`derivatives/neuralreport/`): `qc_passed=True` (`12/12` SNIRF recordings loaded).
- **Omitted upstream files:** Native NIRx `.zip` source archives (containing `.roh`, `.acc`, `.wl1`, `.wl2`, and `_config.hdr` headers with day-level acquisition dates and clock timestamps), duplicate Homer `.nirs` and filtered derivative `.snirf` copies, `_probeInfo.mat` and `_lsl.tri` auxiliary files, `.csv`/`.xlsx` summary tables, and internal `sourcedata/` crosswalk files are omitted from this BIDS repository and remain available at `https://doi.org/10.6084/m9.figshare.29983768.v1`.

## Upstream data citation and published study

- **Upstream dataset (`SourceDatasets`):** Gilani, Hammad; Khan, Haroon; Minhas, Hamza Shabbir; Naseer, Noman; Mirtaheri, Peyman (2025). "Right Knee fNIRS MI Dataset". Figshare, Version 1, https://doi.org/10.6084/m9.figshare.29983768.v1 (`CC-BY-4.0`). (Figshare author display names list first creator as Hammad Nazeer / Hammad Gilani.)
- **Published study (`ReferencesAndLinks`):** Khan, H., Minhas, H. S., Naseer, N., Nazeer, H., & Mirtaheri, P. (2025). *Open-access fNIRS dataset for motor imagery of lower-limb knee and ankle joint tasks*. *Frontiers in Robotics and AI*, https://doi.org/10.3389/frobt.2025.1695169.

## Licence and ethics status

- **Licence recorded for this deposit:** `CC-BY-4.0` (matching the upstream release `10.6084/m9.figshare.29983768.v1` Version `1` and covering the converted BIDS-NIRS files and `derivatives/neuralreport/`; see `LICENSE`).
- **Ethics approvals recorded in `dataset_description.json`:** `"Ethical approval for the study was granted by the Ethical Committee at Air University (Approval No. AU/EA/2021/03/003)."`; `"Ethical approval for the study was granted by the Ethical Committee at Air University (Approval No. AU/EA/2023/02/008)."` (see `10.3389/frobt.2025.1695169`).

## Directory layout
- `dataset_description.json`, `README.md`, `CHANGES`, `LICENSE`, `participants.tsv`, `participants.json`, `task-motorimagery_events.json`: BIDS root metadata and official CC-BY-4.0 license text.
- `sub-p001/`..`sub-p012/nirs/`: 12 subject directories containing 12 continuous-wave SNIRF recordings (`*_task-motorimagery_nirs.snirf`, 40 channels at 10.1725 Hz (10.17 Hz)) with per-file `*_nirs.json`, `*_channels.tsv`, `*_events.tsv`, `*_optodes.tsv`, and `*_coordsystem.json`.
- `code/`: BIDS-NIRS conversion and QC scripts.
- `derivatives/neuralreport/` and `derivatives/fnirs-montage/`: automated signal-quality report and optode montage coordinates.

## Experimental protocol and participant subset

- **Events and trial timing (`*_events.tsv`):** Each run contains 15 events with `duration: 10.0 s` and numeric `trial_type` codes `0`, `1`, and `2` (as stored in the upstream SNIRF stimulus groups): an initial baseline marker (`0`), interleaved motor-imagery task trials (`1` and `2`) separated by rest/baseline markers (`0`), and a trailing baseline marker (`0`). Per the companion paper (`10.3389/frobt.2025.1695169`, PMC12714601), the knee protocol consists of an initial rest followed by 3 repetitions of interleaved 5 s knee flexion and extension motor imagery (MI) tasks, each followed by a 10 s rest period and ending with a final rest; accordingly, `0` corresponds to rest/baseline markers and `1` and `2` correspond to the two knee MI task conditions (flexion and extension, 3 trials each per run).
- **Amputation participant status:** The released `participants.tsv` contains only anonymized `participant_id` entries (`sub-p001`..`sub-p012`) with no clinical or amputation-status column, so this repository does not indicate whether the single participant with a right above-knee amputation from the broader 22-participant study (`10.3389/frobt.2025.1695169`) is among the 12 participants released in `10.6084/m9.figshare.29983768.v1`.
