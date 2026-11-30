[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000986-blue)](https://doi.org/10.82901/nemar.nm000986)

# Functional near-infrared spectroscopy visually evoked measurements and Autism Questionnaire score in adults and children

## What this dataset is
This is a DERIVATIVE dataset. It does not contain raw continuous fNIRS recordings. Each `*_nirs.snirf` file holds
the block-averaged visually evoked haemodynamic response of one participant for one stimulation condition (Homer 3 HRF text export).

The Zenodo record says: "The dataset includes 2 '.zip' files containing artifact-free visually-evoked transients HDF data, exported from Homer 3 (https://github.com/BUNPC/Homer3) in '.txt' format. Subfolders correspond to different stimulation conditions [...] Each txt file is named with the corresponding subject code and contains two events [tagged as 1 (baseline) and 2 (stimulus)]."

The source record offers only these processed responses; the raw continuous recordings are not part of it.

## Contents
- 59 participants, 444 files. Task labels (files): cartoonchosen (80), cartooncontrasthigh (30), cartooncontrasthigh1 (38), cartooncontrastlow (30), cartooncontrastlow1 (38), cartooncontrastlow2 (38), cartooncontrastmid (30), cartoonfixed (80), grayradialcheckerboard (80).
- Each file is one averaged response of 17.105-22.02 s sampled at 10.2041 Hz: HbO, HbR and HbT concentration changes per source-detector channel (channels.tsv labels the unit M, mol/L; the source export does not state a unit and values are of order 1e-6).
- Sidecars declare `RecordingType: epoched` with `EpochLength` equal to the length of the averaged response; the
  events file marks the stimulus onset inside the averaged window as stored in the source.

## Conversion done for NEMAR
Format conversion only: the authors' processed export was written to SNIRF (processed data type 99999) with BIDS sidecars. No filtering, averaging, baseline correction or rescaling.

## Source and licence
- Source record: https://zenodo.org/records/5101912 (doi:10.5281/zenodo.5101911), licence CC-BY-4.0.
- Record creators: Raffaele Mazziotti; Elena Scaffei; Eugenia Conti; Viviana Marchi; Riccardo Rizzi; Giovanni Cioni; Roberta Battini; Laura Baroncelli.
- Associated paper(s): https://doi.org/10.1038/s41398-022-01820-5, https://doi.org/10.1117/1.nph.9.2.025003

## Ethics
Experimental procedures on children were authorized by the Regional Pediatrics Ethics Board (Comitato Etico Pediatrico Regionale-Azienda Ospedaliero-Universitaria Meyer-Firenze, Italy; authorization number 201/2019) and were performed according to the declaration of Helsinki. (europepmc:PMC8826368 (doi:10.1038/s41398-022-01820-5))
## SNIRF container notes
- `/nirs/probe/wavelengths` holds `[0, 0]`. The source does not state the wavelengths. The two zeros are a placeholder, not acquisition values; they are present only because some readers (for example `mne.io.read_raw_snirf`) require the field before they open a file of concentrations.
- HbO and HbR are in `/nirs/data1`, ordered by source-detector pair. HbT is in a second data block of the same file (`/nirs/data2`) with the same time vector, because MNE-Python has no channel type for it and reads `/nirs/data1` only. No value was changed.
- Optode positions are not given by the source and are stored as NaN in the SNIRF probe.
- All 444 files open with `mne.io.read_raw_snirf` (MNE-Python 1.13.2) and pass the pysnirf2 validator; the data arrays are identical to the previous version.
