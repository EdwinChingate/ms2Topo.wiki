## Description

Builds the final aligned feature-table row for one accepted spectral module. It combines precursor m/z/RT summaries, sample occurrence, MS2 support counts, and module-quality statistics.

---
## Key operations

- Extracts the feature-table rows belonging to the module.
- Initializes a descriptor-plus-sample vector.
- Marks sample columns as present for samples represented in the module.
- Computes median, percentile bounds, and IQR-in-ppm for precursor m/z.
- Stores sampling count, number of represented samples, and number of MS2 spectra.
- Copies silhouette and intramodule cosine summary vectors into descriptor positions.
- Computes median, quartiles, and percentile bounds for retention time.
- Stores the final feature ID.
- Returns the completed aligned-sample feature vector.

---
## Code

```python
from __future__ import annotations

import numpy as np

def FeatureModuleStats(All_FeaturesTable,
                       module,
                       SamplesNames,
                       SilhouetteStatsVec,
                       IntramoduleCosineStatsVec,
                       feature_id,
                       sampling_samples = 0,
                       percentile_mz = 5,
                       percentile_RT = 5):

    FeatureTable = All_FeaturesTable[module, :]
    N_samples = len(SamplesNames)
    N_descriptor_cols = 23

    AlignedSamplesVec = np.zeros((N_samples + N_descriptor_cols))
    Samples_ids = np.array(FeatureTable[:, 6],
                           dtype = 'int')
    Samples_ids = set(list(Samples_ids))
    Samples_ids = np.array(list(Samples_ids))
    AlignedSamplesVec_loc = Samples_ids + N_descriptor_cols
    AlignedSamplesVec[AlignedSamplesVec_loc] = 1    
    mz = np.median(FeatureTable[:, 1])
    AlignedSamplesVec[0] = mz
    AlignedSamplesVec[1] = np.percentile(FeatureTable[:, 1],
                                         percentile_mz)
    AlignedSamplesVec[2] = np.percentile(FeatureTable[:, 1],
                                         100 - percentile_mz)
    Q1_mz = np.percentile(FeatureTable[:, 1],
                          25)
    Q3_mz = np.percentile(FeatureTable[:, 1],
                          75)     
    IQR_mz = Q3_mz - Q1_mz    
    AlignedSamplesVec[3] = IQR_mz / mz * 1e6
    AlignedSamplesVec[4] = sampling_samples
    AlignedSamplesVec[5] = len(Samples_ids)
    AlignedSamplesVec[6] = len(module)
    AlignedSamplesVec[7: 12] = SilhouetteStatsVec
    AlignedSamplesVec[12: 17] = IntramoduleCosineStatsVec
    AlignedSamplesVec[17] = np.median(FeatureTable[:, 2])
    AlignedSamplesVec[18] = np.percentile(FeatureTable[:, 2],
                                          25)
    AlignedSamplesVec[19] = np.percentile(FeatureTable[:, 2],
                                          75)  
    AlignedSamplesVec[20] = np.percentile(FeatureTable[:, 2],
                                          percentile_RT)
    AlignedSamplesVec[21] = np.percentile(FeatureTable[:, 2],
                                          100 - percentile_RT)    
    AlignedSamplesVec[22] = int(feature_id)    
    return AlignedSamplesVec
```
---

## Parameters

---

## Input

- [[All_FeaturesTable]]

---

## Output

- [[AlignedSamplesVec]]

---

## Called by

- [[ClosingModule]]
