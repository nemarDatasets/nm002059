[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm002059-blue)](https://doi.org/10.82901/nemar.nm002059)

# Beta power and phase synchronisation across syllable positions during auditory statistical learning

This derivative contains cleaned, epoched EEG from 20 adults in the static visual condition of an auditory statistical learning experiment. The 20 BrainVision recordings contain 7,717 epochs and total 1.92925 hours.

## Source

Jarrad Lum deposited the cleaned EEG at https://osf.io/vsqht under CC-BY-4.0. The conversion covers all 20 distinct `P*_C3_2_RELAX.set` files in the Figure 2 folder. Each is OSF file version 1. The Figure 3 folder repeats the same 20 files with identical SHA-256 hashes. Each recording appears once here. OSF lists no registered project DOI.

The analysis appears in [Lum et al. (2026), Language, Cognition and Neuroscience](https://doi.org/10.1080/23273798.2026.2776200). The [OSF project wiki](https://osf.io/vsqht/wiki/home/) identifies the cohort as the static control group from [Batterink, Mulgrew and Gibbings (2024)](https://doi.org/10.1162/jocn_a_02079). The parent raw EEG deposit is listed in `ReferencesAndLinks` for context. Its recordings and the other experimental conditions were excluded. The conversion also excludes scripts, stimuli, figures, behavioural tables, connectivity matrices and intermediate analysis files.

## Task and processing

`task-auditoryStatLearn` denotes exposure to a continuous stream of four trisyllabic words. Syllable order was fixed within each word and transitions between words varied.

The parent study used a BioSemi ActiveTwo system at 512 Hz with a common mode sensor during acquisition. The deposited RELAX-cleaned files are average-referenced at 250 Hz. Each recording has 66 channels, comprising 64 scalp EEG channels and two mastoid channels (M1 and M2, classified as MISC).

Recordings contain 362 to 397 epochs each. Each epoch spans 225 samples (0.9 s), with its last sample at 0.896 s. The conversion concatenated epochs without further filtering, resampling or re-referencing. **Treat every 225-sample boundary as a discontinuity.**

## Events

The event tables and BrainVision markers retain all 29,581 source events. Each fractional EEGLAB latency is assigned to the nearest sample within its original epoch. This keeps events near the edges inside that epoch. The `epoch` column starts at 1 and `sample` starts at 0. A word marker near an epoch edge can also appear in the adjacent epoch. Each epoch starts with exactly one word onset. Use that marker to identify the aligned word, even when an eye event shares the same sample.

The source script `Figure2.m` maps 112, 110, 105 and 111 to words 1, 2, 3 and 4 respectively. Other numeric codes retain their values and eye event labels retain their original wording.

## File layout

Each participant has one `eeg/` directory containing the BrainVision triplet, EEG sidecar, channel table and event table. The root contains the participant table and data dictionaries. Automated quality summaries are in `derivatives/neuralreport/`.

## Ethics

Batterink, Mulgrew and Gibbings (2024), [accepted manuscript](https://hdl.handle.net/20.500.14721/15177), Participants section, report written consent for the parent experiment.

> The experiment was undertaken with the understanding and written consent of each participant.

The committee approval is reproduced in Mulgrew, J.-J. (2020), [The Role of Neural Entrainment in Statistical Learning](https://hdl.handle.net/20.500.14721/30281), thesis, Western University, Appendix D: Ethics Approval, page 57 (PDF page 66). The thesis reports the same experiment (Western University, principal investigator Laura Batterink, static, congruent and incongruent visual conditions, there also called match and mismatch). The letter is addressed to Dr Laura Batterink and gives Project ID 112359, study title "Behavioral and EEG studies of language learning", application type "Continuing Ethics Review (CER) Form", approval issued 16 August 2019 and expiry 24 August 2020.

> The Western University Non-Medical Research Ethics Board has reviewed this application. This study, including all currently approved documents, has been re-approved until the expiry date noted above.

## License

CC-BY-4.0 applies to the cleaned EEG from Jarrad Lum’s OSF project. See `LICENSE`. The separate parent raw-data project lists no license.
