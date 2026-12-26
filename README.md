[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001198-blue)](https://doi.org/10.82901/nemar.nm001198)

# SSVEP-recognition (Minami et al., 2019)

This EEG derivative contains 44 continuous BrainVision recordings from 11 participants. Minami and colleagues measured steady-state visually evoked potentials (SSVEPs) as participants tried to recognize ambiguous images. The source signals were downsampled from 512 Hz to 200 Hz before conversion to BIDS.

## Source

Tetsuto Minami (2019), *SSVEP-recognition*, [Figshare version 1](https://figshare.com/articles/dataset/SSVEP-recognition/9970619/1), DOI [10.6084/m9.figshare.9970619.v1](https://doi.org/10.6084/m9.figshare.9970619.v1). DataCite lists [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) for this release. The license text is in `LICENSE`.

The companion paper is Minami, Azuma and Nakauchi (2020), [Steady-state visually evoked potential is modulated by the difference of recognition condition](https://doi.org/10.1371/journal.pone.0235309), *PLOS ONE*.

## Scope and task

The paper reports 15 participants. The authors excluded one for poor performance and three for movement artifacts. The Figshare release contains 11 participants with four blocks each. All 44 EEGLAB `.set` and `.fdt` pairs are represented here as BrainVision triplets (`.vhdr`, `.vmrk`, `.eeg`). The original EEGLAB files remain on Figshare. The recordings total 28,817 seconds (8.005 hours).

`task-ssveprecognition` denotes the recognition experiment. Runs `run-1` through `run-4` correspond in order to source blocks `exp1` through `exp4`. Each block comprised 30 trials. After fixation, participants viewed a binary image followed by its grayscale counterpart. Each image flickered at 7.5 Hz for 2.5 seconds. Participants reported recognition after each image.

## Acquisition and conversion

The authors recorded 64 scalp EEG channels with a BioSemi ActiveTwo amplifier at 512 Hz using the CMS/DRL reference system. They also measured horizontal and vertical eye movements. The eight EXG inputs are labeled MISC because the source does not identify the individual EOG connections. The Status trigger channel brings the total to 73 channels.

The continuous EEGLAB files contain resampled signals at 200 Hz. BrainVision stores the samples as 32-bit floating-point values. The Status waveform was resampled along with the EEG. The source provides no discrete event list or trigger code key, so the marker files contain no trial markers and no events tables are supplied.

## Quality control

The automated NeuralReport summary and HTML report in `derivatives/neuralreport/` were generated from the converted recordings.

## Ethics

From the Participants section of [Minami et al. (2020)](https://doi.org/10.1371/journal.pone.0235309)

> The experimental procedures were approved by the Committee for Human Research of Toyohashi University of Technology, and the experiment was strictly conducted in accordance with the approved guidelines of the committee.

## Directory Layout

Data follow standard BIDS organization: each participant folder `sub-<label>/` contains recording files alongside JSON/TSV sidecars. Root-level files include `dataset_description.json`, `participants.tsv`, `participants.json`, `CHANGES`, `LICENSE`, and `README`. Quality-control outputs are stored under `derivatives/neuralreport/`.

## Authorship Note

The upstream Figshare deposit lists Tetsuto Minami as the sole repository creator. Kodai Azuma and Shigeki Nakauchi are included in `dataset_description.json` `Authors` (matching `.nemar/metadata.json`) as co-authors of the associated publication.
