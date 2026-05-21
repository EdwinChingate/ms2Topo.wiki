## Description

Runs the fragment-alignment subworkflow on pooled MS2 data. It groups fragment peaks by m/z proximity, aligns them into matrices, and compresses the result to informative recurrent fragments.

---
## Key operations

- Builds a fragment-level adjacency list from pooled MS2 data.
- Infers the number of spectra from the local spectrum-index column.
- Extracts connected fragment modules from the adjacency graph.
- Aligns fragment modules into intensity and m/z matrices.
- Filters aligned matrices with minimalAlignedFragmentsMat.
- Calculates explained-intensity fractions for the retained fragments.
- Returns aligned matrices, explained-intensity values, and the number of spectra.

---
## Code

```python
from __future__ import annotations

import numpy as np
from AdjacencyList_ms2Fragments import *
from AligniningFragments_in_Feature import *
from minimalAlignedFragmentsMat import *
from ms2_feat_modules import *

def AlignFragmentsEngine(all_ms2,
                         Feature_module = None,
                         Intensity_to_explain = 0.9,
                         min_spectra = 3):

    AdjacencyListFragments, feat_ids = AdjacencyList_ms2Fragments(All_ms2 = all_ms2)
    N_features = np.max(all_ms2[:, -1]).astype(int) + 1
    Frag_Modules = ms2_feat_modules(AdjacencyList = AdjacencyListFragments,
                                    ms2_ids = feat_ids)

    AlignedFragmentsMat, AlignedFragments_mz_Mat = AligniningFragments_in_Feature(Frag_Modules = Frag_Modules,
                                                                                  All_ms2 = all_ms2,
                                                                                  N_features = N_features)   
    AlignedFragmentsMat, AlignedFragments_mz_Mat, Explained_fractionInt = minimalAlignedFragmentsMat(AlignedFragmentsMat = AlignedFragmentsMat,
                                                                                                     AlignedFragments_mz_Mat = AlignedFragments_mz_Mat,
                                                                                                     Intensity_to_explain = Intensity_to_explain,
                                                                                                     min_spectra = min_spectra)

    return [AlignedFragmentsMat, AlignedFragments_mz_Mat, Explained_fractionInt, N_features]
```
---

## Parameters

---

## Input

- [[all_ms2]]

---

## Output

- [[AlignedFragmentsMat,AlignedFragments_mz_Mat,Explained_fractionInt,N_features]]

---

## Functions

- [[AdjacencyList_ms2Fragments]]
- [[AligniningFragments_in_Feature]]
- [[minimalAlignedFragmentsMat]]
- [[ms2_feat_modules]]

---

## Called by

- [[ClusteringSamplingModules]]
- [[CosClusteringEngine]]
- [[align_fragments_engine]]
- [[centroid_modules_extraction]]
- [[cluster_ms2_centroids]]
