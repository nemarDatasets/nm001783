[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001783-blue)](https://doi.org/10.82901/nemar.nm001783)

# EEG Data for: "Composing only by thought: novel application of the P300 brain-computer interface"

BIDS conversion of raw EEG from a study in which people composed music with a P300 brain-computer interface (BCI). The data come from the Zenodo record [10.5281/zenodo.838543](https://doi.org/10.5281/zenodo.838543) and are described in Pinegger et al. (2017), *PLOS ONE*, [10.1371/journal.pone.0181584](https://doi.org/10.1371/journal.pone.0181584).

- 18 participants (`sub-01` to `sub-18`)
- 54 recordings: three tasks per participant, one recording each
- 6 EEG channels at 250 Hz
- 16.26 hours in total: 1.35 h copy-spelling, 6.61 h copy-composing, 8.30 h free-composing

## Source

Zenodo record, DOI [10.5281/zenodo.838543](https://doi.org/10.5281/zenodo.838543), URL https://doi.org/10.5281/zenodo.838543, license CC-BY-4.0. All 54 GDF recordings in the record were converted to BrainVision format. The record's PDF information sheet is not included; its channel list and event codes are given below.

## Participants

The paper reports 17 healthy non-professional musicians and one professional composer. The record gives no age or sex per participant, so `participants.tsv` lists labels only.

## Tasks

| Label | Condition |
|---|---|
| `task-copyspelling` | Participants spelled given words by selecting letters from the P300 matrix. |
| `task-copycomposing` | Participants reproduced a given melody in the music composing software MuseScore. |
| `task-freecomposing` | Participants composed their own melody, for at most 30 minutes. |

Rows and columns of a symbol matrix flashed at random while the participant attended to the symbol to be selected.

## Recording

EEG was recorded with a Mobita amplifier (Twente Medical Systems International B.V.) from Fz, Cz, Pz, PO7, PO8 and Oz. The amplifier forms an average reference from the used electrodes, and the ground was a tap water soaked wrist band. The depositors report no filtering except the integrated anti-aliasing filter (0.2 x sampling frequency).

## Events

Events are in the `*_events.tsv` files and repeated as markers in the `.vmrk` files. The `value` column holds the original code; `trial_type` follows the depositors' table:

| Code | `trial_type` | Meaning |
|---|---|---|
| 1 to 6 | `row_flash` | Row of the P300 matrix flashed |
| 7 to 13 | `column_flash` | Column of the P300 matrix flashed |
| 768 | `trial_start` | Start of trial |
| 16385 to 16420 | `classified_element` | Matrix element returned by the classifier (code minus 16384; top left = 1) |
| 0 and 32768 | `undocumented` | In the source files but not in the depositors' table |

The source files store no event durations. They also do not mark which flashes contained the attended symbol.

## File layout

```
dataset_description.json, README.md, CHANGES, LICENSE
participants.tsv, participants.json
task-<label>_events.json                    column descriptions for the events files
sub-<01-18>/
    sub-XX_scans.tsv                        list of the participant's recordings
    eeg/
        sub-XX_task-<label>_eeg.vhdr        BrainVision header
        sub-XX_task-<label>_eeg.vmrk        BrainVision markers
        sub-XX_task-<label>_eeg.eeg         signal data (32-bit float, microvolts)
        sub-XX_task-<label>_eeg.json        recording details
        sub-XX_task-<label>_channels.tsv    channel list
        sub-XX_task-<label>_events.tsv      event table
derivatives/neuralreport/                   automated quality report
```

## Conversion notes

- Signals were not filtered, re-referenced or resampled. Channels keep their large DC offsets.
- The source files name every channel `eeg` and give no physical unit. Names follow the channel order in the depositors' information sheet.
- Neither the record nor the paper states the unit of the signal values. They are labelled microvolts because of the amplifier's step size: in all 54 recordings the samples change in steps of 0.02441, and the Mobita resolves 24.414 nV per bit (0.024414 µV) according to its [user manual](https://www.biopac.com/wp-content/uploads/Doc85.pdf). Sample values are stored exactly as in the source files, rounded to 32-bit float.
- 47 of the 54 recordings end in missing samples (NaN) in all channels, at most 239 samples (under 1 second). They are kept as in the source.
- Recording dates and participant codes in the source headers were not carried over.

## Quality report

`derivatives/neuralreport/` holds an automated signal quality report on these recordings.

## Ethics

From Pinegger et al. (2017): "They gave written, informed consent before the experiment. The study was approved by the Ethic Committee of the Medical University of Graz, Austria."

## License and citation

CC-BY-4.0 (see `LICENSE`). Please cite the Zenodo record and the paper linked above.
