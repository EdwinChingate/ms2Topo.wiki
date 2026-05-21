## Description

Summarizes off-diagonal cosine similarities within one spectral module. It quantifies internal spectral coherence without being dominated by diagonal self-similarities.

---
## Key operations

- Handles singleton modules by returning all summary values as 1.
- Flattens the module cosine matrix while excluding the diagonal.
- Computes the median off-diagonal cosine similarity.
- When multiple off-diagonal values exist, computes lower percentile, upper percentile, Q1, and Q3.
- Falls back to the median for all summaries when only one off-diagonal value exists.
- Returns module size and five intramodule cosine summaries.

---
## Code

```python
from __future__ import annotations

import numpy as np
from FlatMatrix_woDiag import *

def IntramoduleCosineStats(moduleCosineMat,
                           percentile = 10):
    n = moduleCosineMat.shape[0]
    if n == 1:
        return [1, 1, 1, 1, 1, 1]
    CosineArray = FlatMatrix_woDiag(matrix = moduleCosineMat,
                                    n = n)
    median_CosSim = np.median(CosineArray)
    if len(CosineArray) > 1:        
        min_CosSim = np.percentile(CosineArray,
                                   percentile)
        max_CosSim = np.percentile(CosineArray,
                                   100 - percentile)
        Q1_CosSim = np.percentile(CosineArray,
                               25)
        Q3_CosSim = np.percentile(CosineArray,
                               75)           
    else:
        min_CosSim = median_CosSim
        max_CosSim = median_CosSim
        Q1_CosSim = median_CosSim
        Q3_CosSim = median_CosSim
 
    IntramoduleCosineStatsList = [n,
                                  min_CosSim,
                                  Q1_CosSim,
                                  median_CosSim,
                                  Q3_CosSim,
                                  max_CosSim]
    return IntramoduleCosineStatsList
```
---

## Parameters

---

## Input

- [[moduleCosineMat]]

---

## Output

- [[1,1,1,1,1,1]]
- [[IntramoduleCosineStatsList]]

---

## Functions

- [[FlatMatrix_woDiag]]

---

## Called by

- [[IntramoduleSimilarityCalc]]
