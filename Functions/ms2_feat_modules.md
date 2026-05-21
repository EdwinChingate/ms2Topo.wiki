## Description

Converts an adjacency list and a set of node IDs into connected modules. In the workflow, this is used both for precursor ambiguity sets and fragment-alignment groups.

---
## Key operations

- Initializes an empty module list.
- Selects an unvisited candidate node.
- Uses recursive adjacency clustering to recover its connected component.
- Removes the discovered component from the remaining node set.
- Repeats until no node IDs remain.
- Returns the list of connected modules.

---
## Code

```python
from __future__ import annotations

from AdjacencyClustering import *

def ms2_feat_modules(AdjacencyList,ms2_ids):
    Modules=[]
    while len(ms2_ids)>0:        
        ms2_candidate_id=list(ms2_ids)[0]
        module=AdjacencyClustering(ms2_id=ms2_candidate_id,AdjacencyList=AdjacencyList)
        ms2_ids=ms2_ids-set(module)
        Modules.append(module)
    return Modules
```
---

## Parameters

---

## Input

- [[AdjacencyList]]
- [[ms2_ids]]

---

## Output

- [[Modules]]

---

## Functions

- [[AdjacencyClustering]]

---

## Called by

- [[AlignFragmentsEngine]]
- [[Cluster_ms2_Features]]
- [[LowSignalClustering]]
- [[ms2_SpectralSimilarityClustering]]
- [[mz_mz_std_ms1]]
