[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001644-blue)](https://doi.org/10.82901/nemar.nm001644)

This conversion contains the raw surface EMG subset of WSD4FEDSRM: six muscles from all 34 participants during shoulder rotation and maximal voluntary isometric contraction tests.

# WSD4FEDSRM (Wearable sensor data for fatigue estimation during shoulder rotation movements)

Pinned source release: https://doi.org/10.5281/zenodo.8415066. This is the immutable Zenodo record 8415066. License: CC-BY-4.0.

Scope
The source archive contains 8373 CSV files. Of 2040 EMG CSV files, 2034 were combined into 339 six-channel EDF recordings, retaining separate source participants and trials. Six EMG CSV files from one trial are omitted because two contain extreme numeric values that cannot be represented in EDF; all six concurrent channels are excluded together without clipping or interpolation. The other 6333 CSV files contain IMU, PPG, force, ratings, demographics and anthropometry and are omitted from this EMG-only conversion. The archive and its two documentation TXT files are also omitted. The source documentation describes five muscle locations in one paragraph but lists six EMG files; all six actual muscle channels, including pectoralis major, are retained here. Acquisition and deposited sampling rates are 1000 Hz, documented in description.txt. Each source column is labeled EMG(mV). The EDF headers and channel tables declare mV, matching the source EMG(mV) columns; the EDF encoding preserves physical voltage scaling. No filtering, rectification, normalization or resampling is performed. Total duration is 4.497419444 recording hours from sample counts, counting concurrent muscle channels once.

Channel labels
AntDeltoid = anterior deltoid, source anterior_deltoid.csv (dominant side).
Infraspinatus = infraspinatus, source infraspinatus.csv (dominant side).
LatDorsi = latissimus dorsi, source latissimus_dorsi.csv (dominant side).
PectMajor = pectoralis major, source pectoralis_major.csv (dominant side).
PostDeltoid = posterior deltoid, source posterior_deltoid.csv (dominant side).
UpperTrapezius = upper trapezius, source upper_trapezius.csv (dominant side).

Task labels
external3040 = 30-40_ external rotation.
external4050 = 40-50_ external rotation.
external5060 = 50-60_ external rotation.
internal3040 = 30-40_ internal rotation.
internal4050 = 40-50_ internal rotation.
internal5060 = 50-60_ internal rotation.
mvicexternal = MVIC force external rotation (run 1 = first, run 2 = second).
mvicinternal = MVIC force internal rotation (run 1 = first, run 2 = second).
The numeric ranges in rotation tasks denote percent of maximal voluntary isometric contraction force. No within-recording event timestamps are supplied by the EMG CSV files.

Privacy
Source demographic tables, measurement dates and free-text questionnaires are omitted. EDF dates are anonymization placeholders.

Ethics
The study was approved by the Clinical Research Ethics Committee (CREC) of the Cork Teaching Hospitals at the University College Cork under Reference ECM 4 (p) 6/7/2021 & ECM 3 (ww) 09/08/2022 and adhered to ethical regulations.
Source: https://doi.org/10.1038/s41597-024-03254-8.

Omitted EMG source files (relative to the extracted archive):
WSD4FEDSRM.zip_unpacked/WSD4FEDSRM/EMG, IMU, and PPG data/40-50_ internal rotation/Subject 3/EMG data/anterior_deltoid.csv
WSD4FEDSRM.zip_unpacked/WSD4FEDSRM/EMG, IMU, and PPG data/40-50_ internal rotation/Subject 3/EMG data/infraspinatus.csv
WSD4FEDSRM.zip_unpacked/WSD4FEDSRM/EMG, IMU, and PPG data/40-50_ internal rotation/Subject 3/EMG data/latissimus_dorsi.csv
WSD4FEDSRM.zip_unpacked/WSD4FEDSRM/EMG, IMU, and PPG data/40-50_ internal rotation/Subject 3/EMG data/pectoralis_major.csv
WSD4FEDSRM.zip_unpacked/WSD4FEDSRM/EMG, IMU, and PPG data/40-50_ internal rotation/Subject 3/EMG data/posterior_deltoid.csv
WSD4FEDSRM.zip_unpacked/WSD4FEDSRM/EMG, IMU, and PPG data/40-50_ internal rotation/Subject 3/EMG data/upper_trapezius.csv

Acquisition equipment and placement
BTS Bioengineering FREEEMG 300 surface EMG system. Standard pre-gelled 24 mm Covidien Kendall adhesive electrodes on the dominant-side pectoralis major, anterior deltoid, infraspinatus, posterior deltoid, upper trapezius and latissimus dorsi, using the reference areas in Crams Introduction to Surface Electromyography as described in the source paper. The study took place in Cork, Ireland; PowerLineFrequency is 50 Hz based on that acquisition location, not an estimate of signal interference.

Quality-control outputs
The light-tier NeuralReport output consists of derivatives/neuralreport/dataset_description.json, derivatives/neuralreport/summary.json, derivatives/neuralreport/report.html and derivatives/neuralreport/README.md. The HTML is a compact rendering of the summary. These outputs do not establish task-related signal validity. The participant table contains identifiers only; no demographic measurements are included.
