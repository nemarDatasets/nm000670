[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000670-blue)](https://doi.org/10.82901/nemar.nm000670)

# RAW DATA "Systemic psychophysiological response to auditory stimuli"

The original source files (sourcedata/) are not part of this NEMAR copy: they were removed on 2026-12-25.

## Overview and scope of this NEMAR deposit

This repository is a curated BIDS-NIRS (`BIDSVersion` `1.10.0`, SNIRF) release derived from the public dataset "RAW DATA "Systemic psychophysiological response to auditory stimuli"" (`10.6084/m9.figshare.12980765.v3`, Version `3`, https://figshare.com/articles/dataset/RAW_DATA_Systemic_psychophysiological_response_to_auditory_stimuli_/12980765/3). This BIDS-NIRS conversion holds the fNIRS modality subset of Figshare `10.6084/m9.figshare.12980765.v3` (Version 3): 31 participants and 31 continuous-wave fNIRS SNIRF recordings (`task-unknown`, auditory tone-intensity paradigm described in Muñoz-Caracuel et al. 2021, 152 channels: 76 source-detector pairs across two wavelengths at 3.68 Hz (3.67647 Hz)) converted from the 31 Homer `.nirs` files. All four upstream native ZIP archives (`RAW DATA BIOPAC.zip`, `RAW DATA EEG 1-15.zip`, `RAW DATA EEG 16-31.zip`, `RAW DATA NIRS.zip`) are omitted from this repository and remain available on Figshare.

## Source and citation

- **Source title**: RAW DATA "Systemic psychophysiological response to auditory stimuli"
- **Source dataset DOI**: https://doi.org/10.6084/m9.figshare.12980765.v3
- **Source URL**: https://figshare.com/articles/dataset/RAW_DATA_Systemic_psychophysiological_response_to_auditory_stimuli_/12980765/3
- **Pinned source version**: `3`
- **Creators (repository metadata)**: Caracuel, Manuel Muñoz; Ruíz-Martínez, Francisco J.; Domenico, Dalila Di; Muñoz, Vanesa; Brigadoi, Sabrina; Gómez, Carlos M.
- **Licence**: `CC-BY-4.0`
- **How to cite**: Please cite Muñoz-Caracuel, M. et al. (2021), Experimental Physiology (https://doi.org/10.1113/ep089125) and Caracuel, M. M. et al. (2020), 'RAW DATA "Systemic psychophysiological response to auditory stimuli"' (Figshare Version 3, https://doi.org/10.6084/m9.figshare.12980765.v3).

## Dataset summary (measured at HEAD)

- **Modality**: Functional near-infrared spectroscopy (`nirs`, continuous-wave SNIRF)
- **Participants**: 31 (`participants.tsv` columns: `participant_id`)
- **SNIRF recordings**: 31 files (`19.94` hours total)
- **BIDS task labels**: `unknown` (auditory tone-intensity paradigm)
- **Channels per recording**: 152 optical channels (2 wavelengths)
- **Sampling frequency**: 3.68 Hz (3.67647 Hz)
- **Header acquisition dates (`MeasurementDate`)**: `unknown` (coarsened so no day-level acquisition dates are retained)

## Licence and ethics

- **Licence**: Distributed under `CC-BY-4.0`, matching the open licence of the upstream release.
- **Ethics**: Research ethics review for the companion Experimental Physiology study (https://doi.org/10.1113/ep089125) was conducted through the Biomedical Research Ethics Portal of the Regional Government of Andalusia (Portal de Ética de la Investigación Biomédica de la Junta de Andalucía) in accordance with the Declaration of Helsinki; written informed consent was obtained from all participants (recorded in `dataset_description.json` `EthicsApprovals`).

## Quality-control derivatives

- `derivatives/neuralreport/` contains the 4-file automated BIDS quality-control summary (`dataset_description.json`, `README.md`, `summary.json`, and `report.html`) tracked in regular Git under the dataset's `CC-BY-4.0` licence; `derivatives/fnirs-montage/` holds optode montage coordinates.

## Conversion and provenance notes

- Continuous-wave optical time-series samples, time vectors, optode/probe coordinates, and event onsets/durations were converted to BIDS-NIRS SNIRF without filtering, resampling, or rescaling (`code/` documents the conversion scripts).
- Upstream archives, native non-BIDS data copies and auxiliary documents are not included. The source release is cited above.

## File Layout

- `sub-p001/` through `sub-p031/` (31 participants): per-participant `nirs/` directories containing `*_task-unknown_nirs.snirf`, `*_nirs.json`, `*_channels.tsv`, `*_events.tsv`, `*_optodes.tsv`, and `*_coordsystem.json` (152 optical channels per recording at 3.68 Hz (3.67647 Hz)).
- `code/`: conversion and QC scripts (with local paths and personal contact details replaced by placeholders).
- `derivatives/neuralreport/` (`README.md`, `dataset_description.json`, `report.html`, `summary.json`) and `derivatives/fnirs-montage/`: automated QC report and optode montage files.
- Root metadata: `dataset_description.json`, `participants.tsv`, `participants.json`, `task-unknown_events.json`, `CHANGES`, `LICENSE`, and `README`.
