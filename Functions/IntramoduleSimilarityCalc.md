## Description

Calculates intramodule cosine-similarity summaries for every spectral module. It converts a global cosine matrix into per-module coherence statistics.

---
## Key operations

- Initializes one output row per module.
- Extracts the submatrix of cosine similarities for each module.
- Calls IntramoduleCosineStats on the module-specific cosine matrix.
- Stores module size and cosine summary statistics.
- Stores the module ID in the last column.
- Returns the complete intramodule similarity table.

---
## Code

```python
from __future__ import annotations

import numpy as np
from IntramoduleCosineStats import *

def IntramoduleSimilarityCalc(Modules,
                              CosineMat,
                              percentile = 10):
    
    N_modules = len(Modules)
    IntramoduleSimilarity = np.zeros((N_modules, 7))
    
    for module_id in np.arange(N_modules):    
        module = list(Modules[module_id])
        moduleCosineMat = CosineMat[np.ix_(module,
                                           module)]        
        IntramoduleCosineStatsList = IntramoduleCosineStats(moduleCosineMat = moduleCosineMat,
                                                            percentile = percentile)
        IntramoduleSimilarity[module_id, :-1]  = IntramoduleCosineStatsList
        IntramoduleSimilarity[module_id, -1] = module_id
        
    return IntramoduleSimilarity
```
---

## Parameters

---

## Input

- [[Modules]]

---

## Output

- [[IntramoduleSimilarity]]

---

## Functions

- [[IntramoduleCosineStats]]

---

## Called by

- [[CosClusteringEngine]]
- [[OverlappingClustering]]
- [[clustering_spectra_with_spectral_clustering]]
- [[silhouette_overlap_merging]]
