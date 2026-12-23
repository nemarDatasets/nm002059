# Beta power and phase synchronisation across syllable positions during auditory statistical learning

A derivative (cleaned and epoched) EEG dataset: 20 participants, 20 recordings, 7717 epochs of 0.9 s, 1.93 h.

## Source
OSF project https://osf.io/vsqht/, CC-BY-4.0, by Jarrad Lum. It accompanies Lum, Mulgrew, Moreau, Leow, Marinovic, Hill, Joanisse and Batterink (under review), Language, Cognition and Neuroscience. Retrieved 2026-12-15. The project has no registered DOI. The parent study is Batterink, Mulgrew and Gibbings (2024), https://doi.org/10.1162/jocn_a_02079, with raw data at https://osf.io/xk87m/. These 20 participants are its static visual condition.

## Task
Participants listened to a continuous stream of four trisyllabic nonsense words with a fixed syllable order within words.

## Processing state
The parent study recorded with a 64-channel BioSemi ActiveTwo system at 512 Hz. The files converted here (`P*_C3_2_RELAX.set`) were cleaned with RELAX by the source authors, are sampled at 250 Hz, average-referenced and cut into 0.9 s epochs.

## Conversion
The epochs of each file are concatenated into one BrainVision recording, so **the signal is not continuous at epoch boundaries** (every 225 samples). No filtering, resampling or re-referencing was applied here. `sub-NN` is upstream participant `PNN`. Each recording has 66 channels: 64 scalp EEG plus mastoids M1 and M2 (typed MISC).

## Events
`events.tsv` holds every event of the upstream EEGLAB files with its latency and epoch number. Codes 112, 110, 105 and 111 mark the onsets of words 1 to 4 (from the upstream `Figure2.m`). Other codes and the EyeBlink labels are not documented upstream and are kept as stored.

## What was left out
Analysis code, figures, stimulus audio, connectivity matrices, CSV statistics and intermediate MATLAB files of the source project. Behavioural data are not included.

## Ethics
The source deposit states no ethics committee approval. The parent paper states that participants were recruited at Western University and that the experiment was undertaken with the understanding and written consent of each participant; it names no approving committee in the text consulted (accepted manuscript). `EthicsApprovals` is therefore not set.

## License
CC-BY-4.0 as stated by the source project, see `LICENSE`. The parent raw-data project (https://osf.io/xk87m/) lists no licence.

## Derivatives
`derivatives/neuralreport/` holds automated NeuralReport signal-quality summaries.
