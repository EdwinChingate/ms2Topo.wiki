## Description

Builds an adjacency list that groups fragment peaks by overlapping m/z uncertainty windows. This is the fragment-level analogue of precursor neighborhood construction.

---
## Key operations

- Reads fragment m/z and m/z standard-deviation vectors from pooled MS2 data.
- Computes a per-fragment alignment window as the smaller of std_distance times standard deviation and a ppm tolerance.
- Builds minimum and maximum m/z bounds for every fragment.
- For each fragment, finds all fragments with overlapping m/z intervals.
- Stores neighbors in an adjacency list.
- Returns the adjacency list and the set of fragment IDs with neighbors.

---
## Code

```python
from __future__ import annotations

import numpy as np

def AdjacencyList_ms2Fragments(All_ms2,
                               std_distance = 3,
                               ppm_tol = 20):
    mzVec = All_ms2[:, 0]
    mz_stdVec = All_ms2[:, 1]
    mz_std_edgeVec = np.minimum(mz_stdVec * std_distance,
                                ppm_tol / 1e6 * mzVec)
    N_fragments = len(All_ms2[:, 0])
    mzMaxVec = mzVec + mz_std_edgeVec
    mzMinVec = mzVec - mz_std_edgeVec
    AdjacencyList = []
    frag_ids = []
    for feat_id in np.arange(N_fragments):
        mz = mzVec[feat_id]
        mz_std_edge = mz_std_edgeVec[feat_id] 
        min_mz = mz - mz_std_edge
        max_mz = mz + mz_std_edge        
        NearFilter = (mzMaxVec > min_mz) & (mzMinVec < max_mz)
        Neigbours = np.where(NearFilter)[0]    
        AdjacencyList.append(Neigbours)
        if len(Neigbours) > 0:
            frag_ids.append(feat_id)
    frag_ids = set(frag_ids)
    return [AdjacencyList, frag_ids]
```
---

## Parameters

---

## Input

- [[All_ms2]]

---

## Output

- [[AdjacencyList,frag_ids]]

---

## Called by

- [[AlignFragmentsEngine]]
