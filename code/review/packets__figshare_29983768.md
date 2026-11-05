# Review packet: figshare_29983768

- cid: figshare:29983768 | family: snirf | census format: nirs; nirx; snirf | device: NIRx | licence: CC-BY-4.0 | census hours 0.61 | census participants 22
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/figshare_29983768/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/f39c2bb7ec/scripts/fnirs_bids (commit f39c2bb7ec)
- dataset config: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/f39c2bb7ec/scripts/fnirs_bids/configs/figshare_29983768.json

## Gate report
```json
{
 "id": "figshare_29983768",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 349,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 239,
   "warning:JSON_KEY_RECOMMENDED": 109,
   "warning:EVENTS_TSV_MISSING": 1
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 12,
  "ok": 12,
  "data_exact": 12,
  "n_times_ok": 12,
  "time_equal": 12,
  "mne_ok": 12
 },
 "events": {
  "expected": 162,
  "tsv": 162,
  "src_stim_rows": 162,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 0
 },
 "warnings": [],
 "privacy": {
  "n_files": 77,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 77,
 "bytes": 14252457,
 "subjects": 12,
 "hours": 0.609,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format snirf; formats seen {'snirf': 12, 'nirs': 12, 'nirx': 12, 'duplicates_by_fingerprint': 0, 'added_from_listing': 0, 'listing_copies': 0}; selected 12; ok 12; fail 0; subjects 12 (census measured unknown); hours 0.609; subject rules {'auto:stem': 12}
- errors: 0
- first and last recordings (of 12):
  - {"bids": "sub-p001/nirs/sub-p001_task-motorimagery_nirs.snirf", "n_times_src": 1885, "n_times_out": 1885, "n_ch_src": 40, "data_exact": true, "time_equal": true, "events_src": 15, "events_tsv": 15, "events_from": "snirf_stim", "fs": 10.1725, "duration_s": 185.303, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 40}}
  - {"bids": "sub-p002/nirs/sub-p002_task-motorimagery_nirs.snirf", "n_times_src": 1849, "n_times_out": 1849, "n_ch_src": 40, "data_exact": true, "time_equal": true, "events_src": 15, "events_tsv": 15, "events_from": "snirf_stim", "fs": 10.1725, "duration_s": 181.764, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 40}}
  - {"bids": "sub-p003/nirs/sub-p003_task-motorimagery_nirs.snirf", "n_times_src": 1865, "n_times_out": 1865, "n_ch_src": 40, "data_exact": true, "time_equal": true, "events_src": 14, "events_tsv": 14, "events_from": "snirf_stim", "fs": 10.1725, "duration_s": 183.337, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 40}}
  - {"bids": "sub-p011/nirs/sub-p011_task-motorimagery_nirs.snirf", "n_times_src": 1869, "n_times_out": 1869, "n_ch_src": 40, "data_exact": true, "time_equal": true, "events_src": 15, "events_tsv": 15, "events_from": "snirf_stim", "fs": 10.1725, "duration_s": 183.73, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 40}}
  - {"bids": "sub-p012/nirs/sub-p012_task-motorimagery_nirs.snirf", "n_times_src": 1850, "n_times_out": 1850, "n_ch_src": 40, "data_exact": true, "time_equal": true, "events_src": 0, "events_tsv": 0, "events_from": "snirf_stim", "fs": 10.1725, "duration_s": 181.862, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 40}}
- aggregates over recordings: {'data_exact': 12, 'time_equal': 12, 'mne_ok': 12, 'optodes_differ_from_first_run': 0, 'pos_dim_3': 12, 'events_from_snirf_stim': 12}

## Tree (top level + first subject; tree total 77 files)
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-p001
- sub-p002
- sub-p003
- sub-p004
- sub-p005
- sub-p006
- sub-p007
- sub-p008
- sub-p009
- sub-p010
- sub-p011
- sub-p012
- task-motorimagery_events.json
- sub-p001/nirs/sub-p001_task-motorimagery_nirs.json
- sub-p001/nirs/sub-p001_task-motorimagery_nirs.snirf
- sub-p001/nirs/sub-p001_task-motorimagery_events.tsv
- sub-p001/nirs/sub-p001_coordsystem.json
- sub-p001/nirs/sub-p001_task-motorimagery_channels.tsv
- sub-p001/nirs/sub-p001_optodes.tsv

## dataset_description.json
```
{
  "Name": "Right Knee fNIRS MI Dataset",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC-BY-4.0",
  "Authors": [
    "Gilani, Hammad",
    "Khan, Haroon",
    "Minhas, Hamza Shabbir",
    "Naseer, Noman",
    "Mirtaheri, Peyman"
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.6084/m9.figshare.29983768.v1",
    "https://figshare.com/articles/dataset/Right_Knee_fNIRS_MI_Dataset/29983768",
    "https://doi.org/10.3389/frobt.2025.1695169"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "f39c2bb7ec",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.6084/m9.figshare.29983768.v1",
      "URL": "https://figshare.com/articles/dataset/Right_Knee_fNIRS_MI_Dataset/29983768"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release and the associated paper (doi:10.3389/frobt.2025.1695169)."
}

```
## participants.tsv
```
participant_id
sub-p001
sub-p002
sub-p003
sub-p004
sub-p005
sub-p006
sub-p007
sub-p008
sub-p009
sub-p010
sub-p011
sub-p012

```
## participants.json
```
{
  "participant_id": {
    "Description": "BIDS subject label (source code kept when it is a plain code; otherwise replaced by p### to avoid identifying names)"
  }
}

```
## README
```
# Right Knee fNIRS MI Dataset

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Original description (repository metadata, shortened)

This dataset contains functional near-infrared spectroscopy (fNIRS) signals recorded during motor imagery (MI) tasks of lower limb movements. Data were collected from 22 healthy participants using the NIRSport2 system (NIRx Medical Technologies, Germany) at a sampling frequency of 10.1725 Hz. Each [...]

## Source

- Repository: figshare (figshare:29983768)
- Dataset DOI: https://doi.org/10.6084/m9.figshare.29983768.v1
- URL: https://figshare.com/articles/dataset/Right_Knee_fNIRS_MI_Dataset/29983768
- Creators (repository metadata): Gilani, Hammad; Khan, Haroon; Minhas, Hamza Shabbir; Naseer, Noman; Mirtaheri, Peyman
- Publication year: 2025
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)
- Associated paper: doi:10.3389/frobt.2025.1695169 (Open-access fNIRS dataset for motor imagery of lower-limb knee and ankle joint tasks) [paper link (confirmed, repo;title)]

## Contents of this copy

- Recordings converted: 12 of 12 selected (snirf files in the release); subjects: 12; total duration: 0.609 h.
- fNIRS recording files found by the census, by format: {'snirf': 12, 'nirs': 12, 'nirx': 12}. Only the snirf files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'csv': 22, 'hdr': 12, 'wl1': 12, 'mat': 12, 'roh': 12, 'nirs': 12, 'wl2': 12, 'acc': 11, 'tri': 11}. They stay available from the source repository.
- The release also holds processed copies of every session (filtered, z-normalised, 120 channels RAW/dOD/HbO/HbR; file suffix _..._ZNORM_BLZA10), 22 headerless processed matrices sub1.csv-sub22.csv (the same processed signals, no time vector, events or probe), the NIRx raw folders (.zip, .wl1/.wl2, .hdr), Homer .nirs copies, probeInfo/config/calibration files and digitised fiducials (digpts.txt); only the 12 raw SNIRF sessions are converted.
- Tasks (BIDS task labels): motorimagery.
- Device (census): NIRx.
- Wavelengths (census, nm): 760; 850.
- Signal type (census): Hb concentration (SNIRF processed: HbO HbR RAW dOD); processed (SNIRF 99999); raw CW intensity (Homer .nirs d); raw CW intensity (NIRx .wl1/.wl2); raw CW intensity (SNIRF dataType 1).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 480}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 12 converted subjects. The release has no per-subject demographic table, so only participant_id is given.
- Source participant numbers (from the release's per-session description files and the matching subN.csv files): sub-p001 = 1, sub-p002 = 3, sub-p003 = 7, sub-p004 = 8, sub-p005 = 10, sub-p006 = 11, sub-p007 = 15, sub-p008 = 16, sub-p009 = 17, sub-p010 = 18, sub-p011 = 19, sub-p012 = 21 (its description file says 5, but its data equal sub21.csv).

## Conversion

- SNIRF files were copied object by object (signals, time, probe, stimuli and auxiliary groups unchanged). Only /nirs/metaDataTags was rewritten: SubjectID set to the BIDS label, MeasurementDate reduced to year-month-01 (or set to unknown when the tag held no date), and tags outside a technical allow-list (units, manufacturer, model, software version, measurement time of day) dropped.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 12 of 12 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.

## Optode positions

- Positions stored in the source files were kept as they are (dimensions seen: [3]). The coordinate frame is not stated in the files, so coordsystem.json says Other.
- Census position class: (a) MNI / template 3D.

## Events

- 162 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- trial_type is the SNIRF stim name (0, 1, 2), kept as in the source. 0 blocks alternate with 1 and 2 blocks and appear to be rest; the release does not define 1 and 2 (the description names knee flexion and extension imagery). Every block is stored with a 10 s duration, although each 1/2 block is followed by a 0 block about 5 s later.

## Known gaps

- The release covers 22 participants, but raw recordings exist for 12 of them only; participants 2, 4, 5, 6, 9, 12, 13, 14, 20 and 22 are present only as processed matrices (subN.csv) and are not included..
- sub-p012 (participant 21) has no event markers and no auxiliary channels in its SNIRF file..
- The 2023-01 session numbered 8 in this release has the same date stem as the session numbered 9 in the sibling Right Ankle release (figshare 29983615); the release does not say whether they are the same person..
- The other SNIRF files carry 6 auxiliary channels (accelerometer and gyroscope x, y, z), kept unchanged..


```
## sample sub-p001/nirs/sub-p001_task-motorimagery_nirs.json
```
{
  "TaskName": "motorimagery",
  "SamplingFrequency": 10.1725,
  "NIRSChannelCount": 40,
  "NIRSSourceOptodeCount": 8,
  "NIRSDetectorOptodeCount": 8,
  "RecordingDuration": 185.303,
  "RecordingType": "continuous",
  "Manufacturer": "NIRx Medizintechnik GmbH"
}

```
## sample sub-p001/nirs/sub-p001_task-motorimagery_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 760	NIRSCWAMPLITUDE	S1	D1	760.0	n/a	good
S1_D2 760	NIRSCWAMPLITUDE	S1	D2	760.0	n/a	good
S1_D3 760	NIRSCWAMPLITUDE	S1	D3	760.0	n/a	good
S2_D1 760	NIRSCWAMPLITUDE	S2	D1	760.0	n/a	good
S2_D3 760	NIRSCWAMPLITUDE	S2	D3	760.0	n/a	good
S2_D4 760	NIRSCWAMPLITUDE	S2	D4	760.0	n/a	good
S3_D2 760	NIRSCWAMPLITUDE	S3	D2	760.0	n/a	good
S3_D3 760	NIRSCWAMPLITUDE	S3	D3	760.0	n/a	good
S4_D3 760	NIRSCWAMPLITUDE	S4	D3	760.0	n/a	good
S4_D4 760	NIRSCWAMPLITUDE	S4	D4	760.0	n/a	good
S5_D5 760	NIRSCWAMPLITUDE	S5	D5	760.0	n/a	good
S5_D6 760	NIRSCWAMPLITUDE	S5	D6	760.0	n/a	good
S5_D7 760	NIRSCWAMPLITUDE	S5	D7	760.0	n/a	good
S6_D5 760	NIRSCWAMPLITUDE	S6	D5	760.0	n/a	good
S6_D7 760	NIRSCWAMPLITUDE	S6	D7	760.0	n/a	good
S6_D8 760	NIRSCWAMPLITUDE	S6	D8	760.0	n/a	good
S7_D6 760	NIRSCWAMPLITUDE	S7	D6	760.0	n/a	good
S7_D7 760	NIRSCWAMPLITUDE	S7	D7	760.0	n/a	good
S8_D7 760	NIRSCWAMPLITUDE	S8	D7	760.0	n/a	good
S8_D8 760	NIRSCWAMPLITUDE	S8	D8	760.0	n/a	good
S1_D1 850	NIRSCWAMPLITUDE	S1	D1	850.0	n/a	good
S1_D2 850	NIRSCWAMPLITUDE	S1	D2	850.0	n/a	good
S1_D3 850	NIRSCWAMPLITUDE	S1	D3	850.0	n/a	good
S2_D1 850	NIRSCWAMPLITUDE	S2	D1	850.0	n/a	good
S2_D3 850	NIRSCWAMPLITUDE	S2	D3	850.0	n/a	good
S2_D4 850	NIRSCWAMPLITUDE	S2	D4	850.0	n/a	good
S3_D2 850	NIRSCWAMPLITUDE	S3	D2	850.0	n/a	good
S3_D3 850	NIRSCWAMPLITUDE	S3	D3	850.0	n/a	good
S4_D3 850	NIRSCWAMPLITUDE	S4	D3	850.0	n/a	good
S4_D4 850	NIRSCWAMPLITUDE	S4	D4	850.0	n/a	good
S5_D5 850	NIRSCWAMPLITUDE	S5	D5	
```
## sample sub-p001/nirs/sub-p001_task-motorimagery_events.tsv
```
onset	duration	trial_type	value
1.572864	10.0	0	1.0
46.497792	10.0	1	1.0
51.511296	10.0	0	1.0
61.538304	10.0	2	1.0
66.551808	10.0	0	1.0
76.578816	10.0	1	1.0
81.494016	10.0	0	1.0
91.521024	10.0	2	1.0
96.534528	10.0	0	1.0
106.561536	10.0	1	1.0
111.57504	10.0	0	1.0
121.503744	10.0	2	1.0
126.517248	10.0	0	1.0
136.544256	10.0	0	1.0
181.567488	10.0	0	1.0

```
## sample sub-p001/nirs/sub-p001_optodes.tsv
```
name	type	x	y	z
S1	source	-39.835	-9.543	89.911
S2	source	-63.1	23.879	52.682
S3	source	-69.286	-48.011	65.668
S4	source	-84.098	-13.846	24.756
S5	source	38.717	-8.599	90.282
S6	source	62.315	24.986	53.08
S7	source	69.044	-46.885	66.427
S8	source	83.687	-11.831	25.487
D1	detector	-35.971	27.644	77.821
D2	detector	-39.429	-48.345	92.764
D3	detector	-70.634	-11.463	63.077
D4	detector	-77.435	19.001	18.879
D5	detector	35.174	28.261	77.967
D6	detector	38.78	-47.709	93.218
D7	detector	69.701	-9.782	63.617
D8	detector	76.997	20.379	19.465

```
## sample sub-p001/nirs/sub-p001_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "mm",
  "NIRSCoordinateSystemDescription": "Optode positions as stored in the source file probe (3-D). The source file does not state the coordinate frame, so it is reported as Other; positions were not transformed or replaced by a template."
}

```
