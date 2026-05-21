## Description

Builds a precursor-space adjacency list from MS2 summary rows using overlapping m/z and retention-time windows. It creates the coarse precursor ambiguity sets that are later refined by MS2 evidence.

---
## Key operations

- Counts candidate precursor/MS2 observations.
- Uses either row-specific m/z confidence intervals or a fixed m/z tolerance.
- Computes minimum and maximum m/z bounds.
- Uses either row-specific RT bounds or a fixed RT tolerance around RT.
- For each feature row, finds rows whose m/z and RT intervals overlap.
- Stores neighboring row indices in an adjacency list.
- Collects feature IDs with at least one neighbor.
- Returns the adjacency list and feature ID set.

---
## Code

```python
from __future__ import annotations

import numpy as np

def AdjacencyListFeatures(MS2_features,
                          mz_col = 3,
                          mz_CI_col = 8,
                          RT_col = 2,
                          minRT_col = 12,
                          maxRT_col = 13,
                          RT_tol = 0,
                          mz_Tol = 0):
    N_possible_feat = len(MS2_features[:,0])
    if mz_Tol == 0:
        mz_CI_Vec = MS2_features[:,mz_CI_col]
    else:
        mz_CI_Vec = np.ones(N_possible_feat)*mz_Tol
    mzVec = MS2_features[:,mz_col]
    mzMaxVec = mzVec+mz_CI_Vec
    mzMinVec = mzVec-mz_CI_Vec
    if RT_tol == 0:
        RTMaxVec = MS2_features[:,maxRT_col]
        RTMinVec = MS2_features[:,minRT_col]
    else:
        RTMaxVec = MS2_features[:,RT_col]+RT_tol
        RTMinVec = MS2_features[:,RT_col]-RT_tol
    AdjacencyList = []
    feat_ids = []
    for feat_id in np.arange(N_possible_feat):
        min_mz = mzMinVec[feat_id]
        max_mz = mzMaxVec[feat_id]
        min_RT = RTMinVec[feat_id]
        max_RT = RTMaxVec[feat_id]       
        NearFilter = (mzMaxVec >= min_mz) & (mzMinVec <= max_mz) & (RTMaxVec >= min_RT) & (RTMinVec <= max_RT)
        Neigbours = np.where(NearFilter)[0]    
        AdjacencyList.append(Neigbours)
        if len(Neigbours) > 0:
            feat_ids.append(feat_id)
    feat_ids = set(feat_ids)
    return [AdjacencyList,feat_ids]
```
---

## Parameters

---

## Input

- [[MS2_features]]

---

## Output

- [[AdjacencyList,feat_ids]]

---

## Called by

- [[Cluster_ms2_Features]]
- [[ms2_SpectralSimilarityClustering]]
