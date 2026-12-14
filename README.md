[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001100-blue)](https://doi.org/10.82901/nemar.nm001100)

# Tononi Serial Awakenings: High-Density Sleep EEG and Dream Mentation

## What this dataset is

BIDS (raw) EEG dataset: Tononi Serial Awakenings: High-Density Sleep EEG and Dream Mentation. This deposit contains 39 participant(s); 287 EEG recording(s); task(s): sleep. Source record: https://doi.org/10.26180/23306054.v4 (Version 4; https://bridges.monash.edu/articles/dataset/Tononi_Serial_Awakenings/23306054/4).
Dream EEG and Mentation (DREAM) database package: 287 high-density (256-channel HydroCel GSN + Cz, 500 Hz) serial-awakening sleep EEG recordings from 39 participants (9.57 hours), paired with dream experience reports.

Dream EEG and Mentation (DREAM) dataset
=======================================


Dataset information
-------------------

- Common name: Tononi Serial Awakenings
- Full name: N/A
- Authors: Francesca Siclari, Benjamin Baird, Lampros Perogamvros, Melanie Boly, Joshua LaRocque, Giulio Tononi
- Location: Madison, WI
- Year: 2016
- Set ID: 13
- Amendment: 3
- Corresponding author ID: 17

Previous publications:  
Siclari et al Nature Neuroscience 2017

Correspondence:  
Lampros Perogamvros (email: lampros.perogamvros@unige.ch)


Metadata
--------

- Key ID: 25
- Date entered: 2026-11-19T03:23:07+00:00
- Number of samples: 287
- Number of subjects: 39
- Proportion REM: 0%
- Proportion N1: 0%
- Proportion N2: 100%
- Proportion W: 0%
- Proportion experience: 43%
- Proportion no-experience: 37%
- Proportion healthy: 100%
- Provoked awakening: Yes
- Time of awakening: Night
- Form of response: Free
- Date approved: 2026-11-19T03:27:02+00:00


How to decode data files
------------------------

File "Data/HydroCelGSN256v10.sfp" gives the channel locations for all PSGs. It is a BESA surface point coordinate or EGI-xyz Cartesian coordinate file (.sfp); details about this format may be found at http://wiki.besa.de/index.php?title=Working_With_Additional_Files&oldid=5145.

File "Data/AdditionalData.csv" contains data on "Perception (0=no perception, 5=maximum perception)", "Thought (0=no thought, 5=maximum thought)" and "Subjective duration of experience (1=0-5s, 2=>5-10s, 3=>10s-1min, 4=>1-10min, 5=>10min-1h, 6=>1h)".



### Treatment group codes ###

N/A


Experimental description
------------------------

**Amendment 3 Note**

- Updated and added data to "Data/AdditionalData.csv".
- PSG durations corrected from 121 seconds to 120.

**Amendment 2 Note**

Subjects 37-39 were added.

**Original Description**

Procedure. The procedure used in this study has been described in detail in a previous publication9. Awakenings in the sleep laboratory were performed at pseudorandom intervals, irrespective of sleep stage, using a computerized sound that lasted 1.5 s, which was administered through E-Prime (Psychology Software Tools, Pittsburgh, PA). Subjects were instructed to signal that they had heard the alarm sound and to lie quietly on their back. They then underwent a structured interview via intercom about their mental activity that lasted between 20 s and 3.5 min, depending on whether the subject reported a conscious experience and had to answer additional questions related to the content. Signed informed consent was obtained from all participants before the experiment, and ethical approval for the study was obtained from the University of Wisconsin–Madison Institutional Review Board. Data collection and analysis were not performed blind to the conditions of the experiments.

Study participants in experiment 1. Thirty-two healthy subjects (12 males, age 46 ± 13.3 years (mean ± s.d.), range 24–65 years), selected from a group of 69 subjects participating in a larger research project in our laboratory, were included in this experiment. Subjects were randomly selected from the subset of all participants that had at least one DE and NE report in NREM sleep during the same night. Among the 240 awakenings performed in these 32 subjects, 5 had to be excluded for technical problems and 2 because subjects were too somnolent upon awakening to answer questions reliably. Comparisons between DEWR–NE conditions and DE–DEWR conditions were performed in the subset of these participants (N = 20) that had all three types (DE, DEWR, NE) of report during the same night. In REM sleep, only 6 of the 69 participants presented both DE and NE. They were all included in the analysis.

Sleep recordings. Recordings were made at the Wisconsin Center for Sleep and Consciousness. They were performed using a 256-channel high-density EEG (hd-EEG) system (Electrical Geodesics, Inc., Eugene, Ore.). Four of the 256 electrodes placed at the outer canthi of the eyes were used to monitor eye movements; additional polysomnography channels were used to record submental electromyography. Sleep scoring was performed over 30-s epochs, according to standard criteria.


### DREAM categorization procedure ###

We have converted dream categories in Records.csv as DE = Experience, DEWR = Experience without recall, NE = No Experience.


Technical details
-----------------

N/A


### Data acquisition ###

EGI Geodesic with concurrent Alice PSG


### Data preprocessing ###

Raw data (no preprocessing)

## Citation and contact

Francesca Siclari, Benjamin Baird, Lampros Perogamvros, Melanie Boly, Joshua LaRocque, Giulio Tononi. "Tononi Serial Awakenings". https://doi.org/10.26180/23306054.v4 (Version 4; https://bridges.monash.edu/articles/dataset/Tononi_Serial_Awakenings/23306054/4).

## Conversion

Converted to BIDS EEG (`DatasetType`: `raw`) using MNE-BIDS without altering the underlying signal values. Sidecar sampling frequency: 500.0 Hz.

## Licence and ethics status (2026-12-04)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: Signed informed consent was obtained from all participants before the experiment, and ethical approval for the study was obtained from the University of Wisconsin - Madison Institutional Review Board. Signed informed consent was obtained from all participants before the experiment, and ethical approval for the study was obtained from the University of Wisconsin-Madison Institutional Review Board. (PMC5462120, Ethics statement).

## At a glance

- 39 participant(s); 287 EEG recording(s); task(s): sleep; device (sidecar): n/a; sampling 500.0 Hz.
