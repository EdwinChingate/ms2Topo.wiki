## Description

Computes and summarizes similarity-based silhouette values for all modules in a partition. It produces the module-level quality table used later during feature closing.

---
## Key operations

- Computes the silhouette-like vector for the complete partition.
- Initializes an empty list of module summaries.
- Loops through each module.
- Summarizes the module's silhouette values with module_silhouette_vector_summarizer.
- Appends each module summary to the table.
- Returns the module summary table as a NumPy array.

---
## Code

```python
from __future__ import annotations

import numpy as np
from module_silhouette_vector_summarizer import *
from silhouette_vector_calculator import *

def all_modules_silhouette_vector_summarizer(CosineMat,
                                             modules,
                                             percentile = 10):
    """
    Summarize silhouette values for every module.
    """

    silhouette_vector, closest_module_vector = silhouette_vector_calculator(CosineMat = CosineMat,
                                                                            modules = modules)

    modules_silhouette_summary_table = []

    for module in modules:
        module_silhouette_summary = module_silhouette_vector_summarizer(silhouette_vector = silhouette_vector,
                                                                        module = module,
                                                                        percentile = percentile)

        modules_silhouette_summary_table.append(module_silhouette_summary)

    return np.array(modules_silhouette_summary_table)
```
---

## Parameters

---

## Input

- [[CosineMat]]

---

## Output

- [[np.arraymodules_silhouette_summary_table]]

---

## Functions

- [[module_silhouette_vector_summarizer]]
- [[silhouette_vector_calculator]]

---

## Called by

- [[CosClusteringEngine]]
- [[clustering_spectra_with_spectral_clustering]]
