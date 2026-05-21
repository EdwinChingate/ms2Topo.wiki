## Description

Maps fragment modules into aligned fragment-by-spectrum matrices. It turns irregular MS2 peak lists into a shared coordinate system where each row represents a putative fragment class and each column represents a spectrum.

---
## Key operations

- Initializes aligned intensity and aligned m/z matrices with one row per fragment module.
- For each fragment module, extracts the corresponding rows from pooled MS2 data.
- Stores the mean fragment m/z in the first column.
- Uses spectrum IDs stored in the pooled MS2 table to locate spectrum columns.
- Writes fragment intensities into the aligned intensity matrix.
- Writes observed fragment m/z values into the aligned m/z matrix.
- Sorts fragment rows by mean m/z.
- Returns the aligned intensity and m/z matrices.

---
## Code

```python
from __future__ import annotations

import numpy as np

def AligniningFragments_in_Feature(Frag_Modules,
                                   All_ms2,
                                   N_features):
    N_Fragments = len(Frag_Modules)
    AlignedFragmentsMat = np.zeros((N_Fragments,
                                    N_features + 1))
    AlignedFragments_mz_Mat = np.zeros((N_Fragments,
                                        N_features + 1))
    for fragment_id in np.arange(N_Fragments,
                                 dtype = 'int'):
        Fragment_module = Frag_Modules[fragment_id]
        FragmentTable = All_ms2[Fragment_module, :]
        AlignedFragmentsMat[fragment_id, 0] = np.mean(FragmentTable[:, 0])
        AlignedFragments_mz_Mat[fragment_id, 0] = np.mean(FragmentTable[:, 0])
        Fragments_ids = np.array(FragmentTable[:, 10],
                                 dtype = 'int')
        AlignedFragmentsMat_loc = Fragments_ids + 1
        AlignedFragmentsMat[fragment_id, AlignedFragmentsMat_loc] = FragmentTable[:, 9]
        AlignedFragments_mz_Mat[fragment_id, AlignedFragmentsMat_loc] = FragmentTable[:, 0]
    FragmentsOrder = AlignedFragmentsMat[:, 0].argsort()
    AlignedFragmentsMat = AlignedFragmentsMat[FragmentsOrder]
    AlignedFragments_mz_Mat = AlignedFragments_mz_Mat[FragmentsOrder]
    return [AlignedFragmentsMat, AlignedFragments_mz_Mat]
```
---

## Parameters

---

## Input

- [[Frag_Modules]]

---

## Output

- [[AlignedFragmentsMat,AlignedFragments_mz_Mat]]

---

## Called by

- [[AlignFragmentsEngine]]
