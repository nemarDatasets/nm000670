# Review packet: figshare_12980765

- cid: figshare:12980765 | family: homer_nirs | census format: nirs | device: fNIR Devices | licence: CC-BY-4.0 | census hours 19.94 | census participants unknown
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/figshare_12980765/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/18aefc6924/scripts/fnirs_bids (commit 18aefc6924)
- dataset config: none (template defaults)

## Gate report
```json
{
 "id": "figshare_12980765",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 931,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 651,
   "warning:JSON_KEY_RECOMMENDED": 280
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 31,
  "ok": 31,
  "data_exact": 31,
  "n_times_ok": 31,
  "time_equal": 31,
  "mne_ok": 31
 },
 "events": {
  "expected": 30164,
  "tsv": 30164,
  "src_stim_rows": 30164,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 0
 },
 "warnings": [
  "task label unknown"
 ],
 "privacy": {
  "n_files": 192,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 192,
 "bytes": 338038460,
 "subjects": 31,
 "hours": 19.939,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format nirs; formats seen {'nirs': 31, 'duplicates_by_fingerprint': 0}; selected 31; ok 31; fail 0; subjects 31 (census measured unknown); hours 19.939; subject rules {'auto:folder': 31}
- errors: 0
- first and last recordings (of 31):
  - {"bids": "sub-p001/nirs/sub-p001_task-unknown_nirs.snirf", "n_times_src": 8276, "n_times_out": 8276, "n_ch_src": 152, "data_exact": true, "time_equal": true, "events_src": 799, "events_tsv": 799, "events_from": "reader_stim", "fs": 3.67647, "duration_s": 2251.07, "pos_dim": 3, "mne_ok": true, "notes": ["Homer .nirs MATLAB v5", "aux channels in the source (.nirs aux) are not converted"], "types": {"NIRSCWAMPLITUDE": 152}}
  - {"bids": "sub-p002/nirs/sub-p002_task-unknown_nirs.snirf", "n_times_src": 8359, "n_times_out": 8359, "n_ch_src": 152, "data_exact": true, "time_equal": true, "events_src": 980, "events_tsv": 980, "events_from": "reader_stim", "fs": 3.67647, "duration_s": 2273.65, "pos_dim": 3, "mne_ok": true, "notes": ["Homer .nirs MATLAB v5", "aux channels in the source (.nirs aux) are not converted"], "types": {"NIRSCWAMPLITUDE": 152}}
  - {"bids": "sub-p003/nirs/sub-p003_task-unknown_nirs.snirf", "n_times_src": 8382, "n_times_out": 8382, "n_ch_src": 152, "data_exact": true, "time_equal": true, "events_src": 979, "events_tsv": 979, "events_from": "reader_stim", "fs": 3.67647, "duration_s": 2279.9, "pos_dim": 3, "mne_ok": true, "notes": ["Homer .nirs MATLAB v5", "aux channels in the source (.nirs aux) are not converted"], "types": {"NIRSCWAMPLITUDE": 152}}
  - {"bids": "sub-p030/nirs/sub-p030_task-unknown_nirs.snirf", "n_times_src": 8824, "n_times_out": 8824, "n_ch_src": 152, "data_exact": true, "time_equal": true, "events_src": 979, "events_tsv": 979, "events_from": "reader_stim", "fs": 3.67647, "duration_s": 2400.13, "pos_dim": 3, "mne_ok": true, "notes": ["Homer .nirs MATLAB v5", "aux channels in the source (.nirs aux) are not converted"], "types": {"NIRSCWAMPLITUDE": 152}}
  - {"bids": "sub-p031/nirs/sub-p031_task-unknown_nirs.snirf", "n_times_src": 8529, "n_times_out": 8529, "n_ch_src": 152, "data_exact": true, "time_equal": true, "events_src": 979, "events_tsv": 979, "events_from": "reader_stim", "fs": 3.67647, "duration_s": 2319.89, "pos_dim": 3, "mne_ok": true, "notes": ["Homer .nirs MATLAB v5", "aux channels in the source (.nirs aux) are not converted"], "types": {"NIRSCWAMPLITUDE": 152}}
- aggregates over recordings: {'data_exact': 31, 'time_equal': 31, 'mne_ok': 31, 'optodes_differ_from_first_run': 0, 'pos_dim_3': 31, 'events_from_reader_stim': 31}

## Tree (top level + first subject; tree total 192 files)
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
- sub-p013
- sub-p014
- sub-p015
- sub-p016
- sub-p017
- sub-p018
- sub-p019
- sub-p020

## dataset_description.json
```
{
  "Name": "RAW DATA \"Systemic psychophysiological response to auditory stimuli\" (fNIRS)",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC-BY-4.0",
  "Authors": [
    "Caracuel, Manuel Muñoz",
    "Ruíz-Martínez, Francisco J.",
    "Domenico, Dalila Di",
    "Muñoz, Vanesa",
    "Brigadoi, Sabrina",
    "Gómez, Carlos M."
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.6084/m9.figshare.12980765.v3",
    "https://figshare.com/articles/dataset/RAW_DATA_Systemic_psychophysiological_response_to_auditory_stimuli_/12980765"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "18aefc6924",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.6084/m9.figshare.12980765.v3",
      "URL": "https://figshare.com/articles/dataset/RAW_DATA_Systemic_psychophysiological_response_to_auditory_stimuli_/12980765"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release (see SourceDatasets)."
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
sub-p013
sub-p014
sub-p015
sub-p016
sub-p017
sub-p018
sub-p019
sub-p020
sub-p021
sub-p022
sub-p023
sub-p024
sub-p025
sub-p026
sub-p027
sub-p028
sub-p029
sub-p030
sub-p031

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
# RAW DATA "Systemic psychophysiological response to auditory stimuli" (fNIRS)

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Original description (repository metadata, shortened)

Raw data from fNIRS, BIOPAC and EEG recordings of the study "Systemic psychophysiological response to auditory stimuli" are added for further or additional

## Source

- Repository: figshare (figshare:12980765)
- Dataset DOI: https://doi.org/10.6084/m9.figshare.12980765.v3
- URL: https://figshare.com/articles/dataset/RAW_DATA_Systemic_psychophysiological_response_to_auditory_stimuli_/12980765
- Creators (repository metadata): Caracuel, Manuel Muñoz; Ruíz-Martínez, Francisco J.; Domenico, Dalila Di; Muñoz, Vanesa; Brigadoi, Sabrina; Gómez, Carlos M.
- Publication year: 2020
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)
- Candidate paper (census link possible, not confirmed): doi:10.1113/ep089125 (Multivariate analysis of the systemic response to auditory stimulation: An integrative approach)

## Contents of this copy

- Recordings converted: 31 of 31 selected (nirs files in the release); subjects: 31; total duration: 19.939 h.
- fNIRS recording files found by the census, by format: {'nirs': 31}. Only the nirs files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'eeg': 31, 'fdt': 31, 'set': 31, 'vhdr': 31, 'vmrk': 31, 'acq': 31}. They stay available from the source repository.
- Tasks (BIDS task labels): unknown.
- Device (census): fNIR Devices.
- Wavelengths (census, nm): 760; 850.
- Signal type (census): raw CW intensity (Homer .nirs d).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 4712}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 31 converted subjects. The release has no per-subject demographic table, so only participant_id is given.

## Conversion

- Homer .nirs files (MATLAB) were written to SNIRF 1.1: raw intensity `d` -> dataTimeSeries (dataType 1), `t` -> time, SD.MeasList -> measurementList, SD.Lambda -> wavelengths, SD.SrcPos/DetPos -> probe positions when non-zero, `s` onsets -> stim groups (CondNames when present). Durations are not stored in Homer `s`, so events.tsv duration is n/a.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 31 of 31 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.
- Notes from the readers: Homer .nirs MATLAB v5; aux channels in the source (.nirs aux) are not converted.

## Optode positions

- Positions stored in the source files were kept as they are (dimensions seen: [3]). The coordinate frame is not stated in the files, so coordsystem.json says Other.
- Census position class: (b) 3D positions, subject/unstated frame.

## Events

- 30164 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.

## Known gaps

- no associated paper identified.


```
## sample sub-p001/nirs/sub-p001_task-unknown_nirs.json
```
{
  "TaskName": "unknown",
  "SamplingFrequency": 3.67647,
  "NIRSChannelCount": 152,
  "NIRSSourceOptodeCount": 17,
  "NIRSDetectorOptodeCount": 38,
  "RecordingDuration": 2251.07,
  "RecordingType": "continuous"
}

```
## sample sub-p001/nirs/sub-p001_task-unknown_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D2 760	NIRSCWAMPLITUDE	S1	D2	760.0	n/a	good
S1_D3 760	NIRSCWAMPLITUDE	S1	D3	760.0	n/a	good
S1_D5 760	NIRSCWAMPLITUDE	S1	D5	760.0	n/a	good
S1_D23 760	NIRSCWAMPLITUDE	S1	D23	760.0	n/a	good
S2_D3 760	NIRSCWAMPLITUDE	S2	D3	760.0	n/a	good
S2_D4 760	NIRSCWAMPLITUDE	S2	D4	760.0	n/a	good
S2_D6 760	NIRSCWAMPLITUDE	S2	D6	760.0	n/a	good
S2_D24 760	NIRSCWAMPLITUDE	S2	D24	760.0	n/a	good
S3_D1 760	NIRSCWAMPLITUDE	S3	D1	760.0	n/a	good
S3_D2 760	NIRSCWAMPLITUDE	S3	D2	760.0	n/a	good
S3_D5 760	NIRSCWAMPLITUDE	S3	D5	760.0	n/a	good
S3_D11 760	NIRSCWAMPLITUDE	S3	D11	760.0	n/a	good
S3_D25 760	NIRSCWAMPLITUDE	S3	D25	760.0	n/a	good
S4_D3 760	NIRSCWAMPLITUDE	S4	D3	760.0	n/a	good
S4_D5 760	NIRSCWAMPLITUDE	S4	D5	760.0	n/a	good
S4_D6 760	NIRSCWAMPLITUDE	S4	D6	760.0	n/a	good
S4_D7 760	NIRSCWAMPLITUDE	S4	D7	760.0	n/a	good
S4_D26 760	NIRSCWAMPLITUDE	S4	D26	760.0	n/a	good
S5_D4 760	NIRSCWAMPLITUDE	S5	D4	760.0	n/a	good
S5_D6 760	NIRSCWAMPLITUDE	S5	D6	760.0	n/a	good
S5_D8 760	NIRSCWAMPLITUDE	S5	D8	760.0	n/a	good
S5_D27 760	NIRSCWAMPLITUDE	S5	D27	760.0	n/a	good
S6_D5 760	NIRSCWAMPLITUDE	S6	D5	760.0	n/a	good
S6_D7 760	NIRSCWAMPLITUDE	S6	D7	760.0	n/a	good
S6_D9 760	NIRSCWAMPLITUDE	S6	D9	760.0	n/a	good
S6_D28 760	NIRSCWAMPLITUDE	S6	D28	760.0	n/a	good
S7_D6 760	NIRSCWAMPLITUDE	S7	D6	760.0	n/a	good
S7_D7 760	NIRSCWAMPLITUDE	S7	D7	760.0	n/a	good
S7_D8 760	NIRSCWAMPLITUDE	S7	D8	760.0	n/a	good
S7_D10 760	NIRSCWAMPLITUDE	S7	D10	760.0	n/a	good
S7_D29 760	NIRSC
```
## sample sub-p001/nirs/sub-p001_task-unknown_events.tsv
```
onset	duration	trial_type	value
410.1760656	n/a	condition_21	1.0
410.7200657	n/a	condition_21	1.0
411.2640658	n/a	condition_21	1.0
411.8080659	n/a	condition_21	1.0
412.352066	n/a	condition_21	1.0
412.624066	n/a	condition_21	1.0
413.1680661	n/a	condition_21	1.0
429.4880687	n/a	condition_1	1.0
430.0320688	n/a	condition_11	1.0
430.5760689	n/a	condition_11	1.0
431.120069	n/a	condition_11	1.0
431.6640691	n/a	condition_11	1.0
432.2080692	n/a	condition_11	1.0
432.4800692	n/a	condition_11	1.0
433.0240693	n/a	condition_11	1.0
447.7120716	n/a	condition_4	1.0
448.2560717	n/a	condition_41	1.0
448.8000718	n/a	condition_41	1.0
449.3440719	n/a	condition_41	1.0
449.888072	n/a	condition_41	1.0
450.160072	n/a	condition_41	1.0
450.7040721	n/a	condition_41	1.0
451.2480722	n/a	condition_41	1.0
467.5680748	n/a	condition_5	1.0
467.8400749	n/a	condition_51	1.0
468.3840749	n/a	condition_51	1.0
468.928075	n/a	condition_51	1.0
469.4720751	n/a	condition_51	1.0
470.0160752	n/a	condition_51	1.0
470.5600753	n/a	condition_51	1.0
470.8320753	n/a	condition_51	1.0
486.8800779	n/a	condition_3	1.0
487.424078	n/a	condition_31	1.0
487.9680781	n/a	condition_31	1.0
488.2400781	n/a	condition_31	1.0
488.7840782	n/a	condition_31	1.0
489.3280783	n/a	condition_31	1.0
489.8720784	n/a	condition_31	1.0
490.4160785	n/a	condition_31	1.0
506.192081	n/a	condition_2	1.0
506.464081	n/a	condition_21	1.0
507.0080811	n/a	condition_21	1.0
507.5520812	n/a	condition_21	1.0
508.0960813	n/a	condition_21	1.0
508.6400814	n/a	condition_21	1
```
## sample sub-p001/nirs/sub-p001_optodes.tsv
```
name	type	x	y	z
S1	source	7.0096	7.94847	1.24034
S2	source	8.45454	4.10671	-3.11307
S3	source	3.54071	7.4147	6.17713
S4	source	7.7063	3.5254	1.77787
S5	source	8.28214	-1.32276	-2.84105
S6	source	5.133	4.35724	5.72101
S7	source	6.98483	-1.80776	2.17789
S8	source	3.5411	-0.559912	6.0556
S9	source	0.00130635	2.54093	7.95865
S10	source	-3.57349	-0.596384	6.01778
S11	source	-3.54746	7.42063	6.16504
S12	source	-5.16682	4.33257	5.68183
S13	source	-7.04897	-1.88896	2.0513
S14	source	-7.73717	3.46485	1.67595
S15	source	-8.25416	-1.37051	-2.94778
S16	source	-7.05597	7.93627	1.16006
S17	source	-8.49096	4.01514	-3.27177
D1	detector	2.92445	10.1604	4.77767
D2	detector	5.40498	9.45684	3.27828
D3	detector	7.88951	6.0848	-0.928309
D4	detector	8.43976	1.9249	-5.32076
D5	detector	6.44619	6.07198	3.58449
D6	detector	8.3727	1.04589	-0.365243
D7	detector	6.24793	1.1841	4.23938
D8	detector	6.91501	-4.34255	-0.545989
D9	detector	2.90707	3.06884	7.31787
D10	detector	3.89391	-3.82175	3.94264
D11	detector	0.0142984	6.49218	7.48532
D12	detector	-0.0105747	-1.2591	6.75733
D13	detector	-2.92568	3.05034	7.30141
D14	detector	-3.96148	-3.86203	3.86725
D15	detector	-6.29377	1.12959	4.16241
D16	detector	-6.91828	-4.37174	-0.643428
D17	detector	-6.4907	6.04993	3.52411
D18	detector	-8.40618	0.955153	-0.522333
D19	detector	-2.91702	10.1848	4.77109
D20	detector	-5.4471	9.47923	3.24084
D21	detector	-7.92701	6.03489	-1.0454
D22	detector	-8.41672	1.86678	-5.42225
D23	detector	7.04718	8.45767	0.796591
D24	detector	8.
```
## sample sub-p001/nirs/sub-p001_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "cm",
  "NIRSCoordinateSystemDescription": "Optode positions as stored in the source file probe (3-D). The source file does not state the coordinate frame, so it is reported as Other; positions were not transformed or replaced by a template."
}

```
