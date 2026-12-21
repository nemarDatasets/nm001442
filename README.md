[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001442-blue)](https://doi.org/10.82901/nemar.nm001442)

# Adolescents EEG Data (Salvia 2026)

**Conversion Scope (Cool and Hot Stroop Study — Adolescent 256-Channel EEG Subset):** Raw continuous 257-channel high-density scalp electroencephalography (`EEG`, 256-channel EGI HydroCel Geodesic Sensor Net `E1-E256` plus vertex reference `E257/Cz` at `1000 Hz`) from **26 typically developing adolescents aged 13-15 years (mean 13.92 +/- 0.63 years, 17 female, 9 male)** (`53` continuous recordings across `task-coolstroop` and `task-hotstroop`, totaling **`14.948398` header-measured hours**), converted from EGI NetStation Simple Binary (`*.raw`) to IEEE float32 BIDS-EEG BrainVision (`*.vhdr`, `*.vmrk`, `*.eeg`, `DatasetType = "raw"`) from Harvard Dataverse deposit `"Adolescents EEG Data"` (`doi:10.7910/DVN/7RNARB`, version `1.0`, `CC0-1.0`; Salvia et al., 2026, *International Journal of Psychophysiology*, `doi:10.1016/j.ijpsycho.2026.113500`).

## Experimental Design and Recording Details

- **Cohort and Companion Deposits**: Part of the three-cohort developmental inhibitory control ERP study deposited on Harvard Dataverse under `CC0-1.0`: Children aged 9-12 years (`doi:10.7910/DVN/VKSJIM`, 19 participants), Adolescents aged 13-15 years (`doi:10.7910/DVN/7RNARB`, 26 participants), and Young Adults aged 18-21 years (`doi:10.7910/DVN/QU4WSD`, 29 participants). All `26` participants in `doi:10.7910/DVN/7RNARB` are right-handed native/fluent French speakers with normal or corrected-to-normal vision.
- **Participant Demographics**: Per-participant `age` and `sex` are recorded as `n/a` in `participants.tsv` because the upstream Dataverse deposit releases only cohort-level summary statistics (mean `13.92 +/- 0.63` years, 17 female, 9 male in Salvia et al., 2026); the 26 participant IDs span `sub-201`..`sub-233`, omitting 7 IDs excluded upstream.
- **Tasks (`task-coolstroop` and `task-hotstroop`)**: In `task-coolstroop`, participants reported the ink color (red, yellow, green, blue) of congruent or incongruent color words while ignoring word meaning. In `task-hotstroop`, participants judged the emotional expression of faces while ignoring congruent or incongruent emotion words displayed beneath each face.
- **Hardware and Conversion**: Recorded continuously at `1000 Hz` via an Electrical Geodesics Inc. (`EGI`) `256-channel HydroCel Geodesic Sensor Net` and `Net Amps 300 1.0.1` DC amplifier with common vertex reference (`Cz`, channel `E257`, impedances `< 100 kOhm`, `50 Hz` mains, no software filters). Converted to BrainVision format via MNE-Python (`mne.io.read_raw_egi` -> `mne.export.export_raw`), stripping embedded NetStation acquisition dates for de-identification while decoding all digital trigger channels (`CoCV`, `CoIV`, `CoCF`, `CoIF`, `HoCV`, `HoIV`, `HoCF`, `HoIF`, `stm+`, `resp`, `fix+`, `fcv+`, `bgin`) into `*_events.tsv`.

## What Was Included and Omitted

- **Included**: All `53` raw EGI `.raw` recordings across all `26` upstream participants in `doi:10.7910/DVN/7RNARB` (`v1.0`).
- **Omitted**: None (all 53 files in `doi:10.7910/DVN/7RNARB` v1.0 are EEG recordings converted to BrainVision).

## Ethics and Source Attribution

- **Upstream Dataset Citation**: Salvia, Emilie (2026). *Adolescents EEG Data* (version `1.0`). Harvard Dataverse. https://doi.org/10.7910/DVN/7RNARB (`CC0-1.0`).
- **Companion Publication**: Salvia, E., Vidal, J., Aite, A., Goubrievsky, A., Cassotti, M., Houdé, O., Borst, G., & Poirel, N. (2026). The development of cool and hot inhibitory control from late childhood to young adulthood: An ERP study. *International Journal of Psychophysiology*, 113500. https://doi.org/10.1016/j.ijpsycho.2026.113500
- **Ethics**: "The study received approval from the Ethics Committee of the Paris Cité University (IRB#2018–64) and complied with the Declaration of Helsinki. Prior to testing, written informed consent was obtained from adult participants and, for children and adolescent participants, from their parents or legal guardians." (`doi:10.1016/j.ijpsycho.2026.113500`)

## Derivatives

- `derivatives/neuralreport/`: Automated quality-control summary (`report.html` self-contained inline SVG, `summary.json`, `dataset_description.json`, `README.md`; 0 external image assets).

## File Layout

- `dataset_description.json`, `participants.tsv`, `participants.json`, `events.json`, `CHANGES`, `README.md`, `LICENSE`: BIDS root metadata, root event-column definitions, and official CC0-1.0 license text.
- `sub-*/eeg/`: 53 BrainVision (`.vhdr`/`.vmrk`/`.eeg`) recordings across 26 subjects (1000 Hz, 257 channels) with `*_eeg.json`, `*_channels.tsv`, and `*_events.tsv`.
- `derivatives/neuralreport/`: Quality-control report (`report.html`, `summary.json`, `dataset_description.json`, `README.md`).
