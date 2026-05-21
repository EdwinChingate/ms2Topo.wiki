## Description

Selects the fragments that explain a target amount of spectral intensity while preferring recurrent fragments. It supports recurrence-aware compression of aligned spectra before similarity analysis.

---
## Key operations

- Identifies fragments not already selected.
- Orders remaining fragments by descending intensity contribution.
- Adds fragments whose abundance exceeds the minimum spectra threshold.
- Tracks rare fragments separately when they fail the recurrence threshold.
- Stops when the target intensity fraction is reached or no informative fragments remain.
- If needed, relaxes the recurrence threshold to zero through a recursive call.
- Returns rare fragments, selected fragments, and accumulated explained intensity.

---
## Code

```python
from __future__ import annotations

import numpy as np

# TODO: unresolved names: fragment

def minimalSpectrum(FragmentsVec,
                    FragmentAbundanceVec,
                    fractionIntensity = 0,
                    RareFragmentsList = [],
                    FragmentsList = [],
                    min_spectra = 3,
                    min_fractionIntensity = 0.9):
    FragmentsLeft = list(set(list(range(len(FragmentsVec)))) - set(FragmentsList))
    FractionContributionOrder = (-FragmentsVec[FragmentsLeft]).argsort()
    FractionContributionOrder = [int(fragment) for fragment in FractionContributionOrder]
    FractionContributionOrder = np.array(FragmentsLeft)[FractionContributionOrder].tolist()
    while (fractionIntensity < min_fractionIntensity) and (len(FractionContributionOrder) > 0):
        fragment_id = int(FractionContributionOrder[0])
        if FragmentsVec[fragment_id] == 0:
            break                
        if FragmentAbundanceVec[fragment_id] > min_spectra:
            fractionIntensity += FragmentsVec[fragment_id]
            FragmentsList.append(fragment_id)
        else: 
            RareFragmentsList.append(fragment_id)
        FractionContributionOrder = np.delete(FractionContributionOrder, 0)
    if (fractionIntensity < min_fractionIntensity) and (min_spectra > 0):
        RareFragmentsList, FragmentsList, fractionIntensity = minimalSpectrum(FragmentsVec = FragmentsVec,
                                                                              FragmentAbundanceVec = FragmentAbundanceVec,
                                                                              fractionIntensity = fractionIntensity,
                                                                              RareFragmentsList = RareFragmentsList,
                                                                              FragmentsList = FragmentsList,
                                                                              min_spectra = 0,
                                                                              min_fractionIntensity = min_fractionIntensity)        
    return [RareFragmentsList, FragmentsList, fractionIntensity]
```
---

## Parameters

---

## Input

- [[FragmentsVec]]

---

## Output

- [[RareFragmentsList,FragmentsList,fractionIntensity]]

---

## Called by

- [[minimalAlignedFragmentsMat]]
