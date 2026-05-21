## Description

Retrieves MS2 spectra from disk for the precursor observations in one feature module and pools their fragment rows into one table. It moves the workflow from precursor-summary rows to raw fragment evidence.

---
## Key operations

- Reads feature-table rows, sample names, and I/O parameters from context and params.
- Iterates through the precursor observations assigned to the module.
- Builds each expected MS2 spectrum CSV path from sample name and spectrum ID.
- Checks whether the spectrum file exists.
- Reads existing spectra from CSV into NumPy arrays.
- Optionally normalizes fragment intensities to unit Euclidean norm.
- Appends a local spectrum index column to every fragment row.
- Accumulates all fragment rows into one pooled MS2 table.
- Tracks which feature rows successfully contributed spectra.
- Returns an empty pair if no spectra are found.

---
## Code

```python
from __future__ import annotations

import numpy as np
import os
import pandas as pd

def Retrieve_and_Join_ms2_for_feature(context,
                                      params):
    """
    Retrieve and join MS2 spectra for the current feature module.

    Expected context keys:
        All_FeaturesTable, Feature_module, SamplesNames

    Relevant params:
        params["columns"]["sample_id_col"]
        params["columns"]["ms2_spec_id_col"]
        params["io"]["ms2Folder"]
        params["io"]["ToAdd"]
        params["io"]["Norm2One"]
    """
    All_FeaturesTable = context["All_FeaturesTable"]
    Feature_module = context["Feature_module"]
    SamplesNames = context["SamplesNames"]

    sample_id_col = params["columns"]["sample_id_col"]
    ms2_spec_id_col = params["columns"]["ms2_spec_id_col"]
    ms2Folder = params["io"]["ms2Folder"]
    ToAdd = params["io"]["ToAdd"]
    Norm2One = params["io"]["Norm2One"]

    N_features = len(Feature_module)
    FeatureTable = All_FeaturesTable[Feature_module, :].copy()
    firstSpec = True
    All_ms2 = []
    spectra_count = 0
    Spectra_idVec = []

    for feature_id in np.arange(N_features, dtype = 'int'):
        features_stats = FeatureTable[feature_id, :]

        if sample_id_col > 0:
            sample_id = int(features_stats[sample_id_col])
        else:
            sample_id = 0

        ms2_spec_id = str(int(features_stats[ms2_spec_id_col]))
        sample_name_id = SamplesNames[sample_id] + ToAdd
        ms2_spectrumLoc = ms2Folder + '/' + sample_name_id + '/' + ms2_spec_id + '.csv'
        ExistSpectrum = os.path.exists(ms2_spectrumLoc)

        if ExistSpectrum:
            ms2_spectrumDF = pd.read_csv(ms2_spectrumLoc, index_col = 0)
            ms2_spectrum = np.array(ms2_spectrumDF)

            if Norm2One:
                Norm = np.sqrt(np.sum(ms2_spectrum[:, 9] * ms2_spectrum[:, 9]))
                ms2_spectrum[:, 9] = ms2_spectrum[:, 9] / Norm

            N_peaks = len(ms2_spectrum[:, 0])
            SpectrumLocVec = np.ones(N_peaks).reshape(-1, 1) * spectra_count
            ms2_spectrum = np.append(ms2_spectrum, SpectrumLocVec, axis = 1)
            Spectra_idVec.append(int(feature_id))
            spectra_count += 1

            if firstSpec:
                All_ms2 = ms2_spectrum.copy()
                firstSpec = False
            else:
                All_ms2 = np.append(All_ms2, ms2_spectrum, axis = 0)

    if len(All_ms2) == 0:
        return [[], []]

    return [All_ms2, Spectra_idVec]
```
---

## Parameters

---

## Input

- [[context]]

---

## Output

- [[,]]
- [[All_ms2,Spectra_idVec]]

---

## Called by

- [[ClusteringSamplingModules]]
- [[CosClusteringEngine]]
- [[CosineOverlappingClustering]]
- [[EvaluateRemainingAnalyticalSamples]]
- [[Retrieve_ms2_afterSampling]]
- [[align_fragments_engine]]
- [[centroid_modules_extraction]]
- [[k_nn_cosine_similarity_space]]
- [[nearest_centroid_classification]]
