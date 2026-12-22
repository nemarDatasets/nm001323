[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001323-blue)](https://doi.org/10.82901/nemar.nm001323)

# Auditory Intention Decoding (AID) dataset

## Overview

BIDS (`raw`) EEG dataset for the **Auditory Intention Decoding (AID)** paradigm, accompanying Žák & Grosse-Wentrup (2025), *"Auditory Tagging: Improving Performance of Auditory Brain-Computer Interfaces by Modulating Stimuli"* (`doi:10.1109/smc58881.2025.11342539`) and Michal Robert Žák's master thesis *"Towards an intention decoding auditory BCI"* (`https://repositorium.meduniwien.ac.at/obvumwhs/content/titleinfo/11238767`).

Participants listened sequentially to spoken three-digit numbers presented either unmodulated (`Raw`) or modulated with one of three auditory tagging techniques (`AM` amplitude modulation, `FM` frequency modulation, or `Binaural` beat tagging) while silently attending to a prompted target number, responding via spacebar on occasional invalid-sentence attention checks, and completing eyes-open and eyes-closed resting-state baseline blocks.

- **Upstream source**: Zenodo `https://doi.org/10.5281/zenodo.15332758` (Version 1, `CC-BY-4.0`)
- **Authors**: Žák, Michal Robert; Grosse-Wentrup, Moritz (University of Vienna)
- **Subjects**: **11** (`sub-01` through `sub-11`)
- **Sessions**: **11** (`ses-01` for every subject)
- **Recordings**: **13** continuous BrainVision EEG recordings (`sub-01`, `sub-02`, `sub-04`, `sub-05`, `sub-07`–`sub-11` have 1 run each; `sub-03` and `sub-06` each have `run-1` and `run-2`; total duration **13.2372 hours** / `47,653.753 s` measured from headers)
- **Task**: `auditoryintention`
- **Channels**: **128** channels per recording (**126 EEG** 10-20/10-10 scalp channels + **2 MISC** auxiliary channels `Audio left` and `Audio right` capturing stereo audio stimulus lines), `channel_counts=[128]` across all 13 recordings
- **Sampling rate**: **1000.0 Hz** across all 13 recordings
- **Hardware**: **Bittium NeurOne Tesla** EEG amplifier system with a 128-channel **EasyCap** cap inside a spring-suspended acoustically and RF-shielded EEG cabin, exported to BrainVision format (`NeurOne 24-bit data format to GDR format conversion`)

## Ethics

The experiments conducted as part of this study were approved by the ethics committee of the University of Vienna on 06.05.2024. Decision of the Ethics Committee reference number: 01151. (Source: Michal Robert Žák, Master Thesis *Towards an intention decoding auditory BCI*, Medical University of Vienna repository `https://repositorium.meduniwien.ac.at/obvumwhs/content/titleinfo/11238767`, Appendix D; accompanying Žák & Grosse-Wentrup 2025, `doi:10.1109/smc58881.2025.11342539`).

## What was converted and what was omitted

- Every EEG BrainVision recording (`13` `.vhdr`/`.vmrk`/`.eeg` triplets across `11` subjects) from Zenodo `10.5281/zenodo.15332758` was converted losslessly without altering signal samples or sampling rate (`1000.0 Hz`). In 4 upstream BrainVision header/marker files whose internal `DataFile`/`MarkerFile` text did not match the BIDS-renamed stem, those text pointers were updated to match the renamed companion files.
- Non-recording auxiliary files in the upstream Zenodo archive (`11` `.log` files, `11` `.csv` files, and `2` `.md` documentation files) are not included in this BIDS deposit and remain available at `https://doi.org/10.5281/zenodo.15332758`. `participants.tsv` lists `participant_id` only (`sub-01`..`sub-11`).

## Events and Trigger Mapping

Each recording has a `*_events.tsv` and `*_events.json` sidecar listing stimulus markers (`onset`, `duration`, `trial_type`, `value`, `sample`). In `1.0.2`, `value` was standardized across all 13 recordings to match the canonical trigger codes documented in Zenodo `10.5281/zenodo.15332758` (code `200 = INACTIVE` is defined upstream but does not occur in any recording):

| `value` | `trial_type` | Trigger Name | Description |
| --- | --- | --- | --- |
| `1` | `Stimulus/S  1` | `INTRODUCTION` | Experiment introduction screen/phase |
| `2` | `Stimulus/S  2` | `EXPERIMENT_INTRODUCTION` | Main experiment introduction |
| `3` | `Stimulus/S  3` | `EXPERIMENT` | Start of main experiment block |
| `4` | `Stimulus/S  4` | `BREAK_START` | Start of rest break between blocks |
| `5` | `Stimulus/S  5` | `OUTRO` | End of experiment outro |
| `6` | `Stimulus/S  6` | `EXAMPLE` | Example practice block |
| `7` | `Stimulus/S  7` | `EXAMPLE_INTRODUCTION` | Example practice block introduction |
| `8` | `Stimulus/S  8` | `ATTENTION_CHECK` | Attention check prompt |
| `20` | `Stimulus/S 20` | `RESTING_STATE_EYES_OPEN_INTRODUCTION` | Eyes-open resting-state introduction |
| `21` | `Stimulus/S 21` | `RESTING_STATE_EYES_OPEN` | Eyes-open resting-state block |
| `22` | `Stimulus/S 22` | `RESTING_STATE_EYES_CLOSED_INTRODUCTION` | Eyes-closed resting-state introduction |
| `23` | `Stimulus/S 23` | `RESTING_STATE_EYES_CLOSED` | Eyes-closed resting-state block |
| `50` | `Stimulus/S 50` | `OPTION_START_RAW` | Non-target spoken option onset (Raw unmodulated) |
| `51` | `Stimulus/S 51` | `OPTION_START_AM` | Non-target spoken option onset (Amplitude Modulation tagger) |
| `52` | `Stimulus/S 52` | `OPTION_START_FM` | Non-target spoken option onset (Frequency Modulation tagger) |
| `56` | `Stimulus/S 56` | `OPTION_START_BINAURAL` | Non-target spoken option onset (Binaural beat tagger) |
| `69` | `Stimulus/S 69` | `OPTION_END` | Non-target spoken option offset |
| `70` | `Stimulus/S 70` | `TARGET_START_RAW` | Attended target spoken option onset (Raw unmodulated) |
| `71` | `Stimulus/S 71` | `TARGET_START_AM` | Attended target spoken option onset (Amplitude Modulation tagger) |
| `72` | `Stimulus/S 72` | `TARGET_START_FM` | Attended target spoken option onset (Frequency Modulation tagger) |
| `76` | `Stimulus/S 76` | `TARGET_START_BINAURAL` | Attended target spoken option onset (Binaural beat tagger) |
| `89` | `Stimulus/S 89` | `TARGET_END` | Attended target spoken option offset |
| `100` | `Stimulus/S100` | `NEW_PROMPT` | New target-number prompt onset |
| `101` | `Stimulus/S101` | `NEW_STIMULUS` | Spoken stimulus sequence onset |
| `102` | `Stimulus/S102` | `END_STIMULUS` | Spoken stimulus sequence offset |
| `120` | `Stimulus/S120` | `ATTENTION_CHECK_ACTION` | Participant spacebar response to attention check |

## Directory layout

```text
.
├── CHANGES
├── LICENSE
├── README.md
├── dataset_description.json
├── participants.json
├── participants.tsv
├── derivatives/
│   └── neuralreport/
│       ├── README.md
│       ├── dataset_description.json
│       ├── report.html
│       └── summary.json
└── sub-01/ ... sub-11/ (11 subjects)
    └── ses-01/ (11 sessions total)
        ├── sub-<id>_ses-01_scans.tsv
        └── eeg/
            ├── sub-<id>_ses-01_task-auditoryintention[_run-1|2]_channels.tsv
            ├── sub-<id>_ses-01_task-auditoryintention[_run-1|2]_eeg.eeg
            ├── sub-<id>_ses-01_task-auditoryintention[_run-1|2]_eeg.json
            ├── sub-<id>_ses-01_task-auditoryintention[_run-1|2]_eeg.vhdr
            ├── sub-<id>_ses-01_task-auditoryintention[_run-1|2]_eeg.vmrk
            ├── sub-<id>_ses-01_task-auditoryintention[_run-1|2]_events.json
            └── sub-<id>_ses-01_task-auditoryintention[_run-1|2]_events.tsv
```

## Citation

Žák, M. R., & Grosse-Wentrup, M. (2025). *Auditory Intention Decoding (AID) dataset*. Zenodo. https://doi.org/10.5281/zenodo.15332758

Žák, M. R., & Grosse-Wentrup, M. (2025). Auditory Tagging: Improving Performance of Auditory Brain-Computer Interfaces by Modulating Stimuli. *IEEE International Conference on Systems, Man, and Cybernetics (SMC)*. https://doi.org/10.1109/smc58881.2025.11342539
