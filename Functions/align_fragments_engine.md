## Description

Coordinates spectrum retrieval and fragment alignment for one raw precursor module. It wraps disk retrieval, fragment grouping, alignment, and recurrence-aware compression into one callable stage.

---
## Key operations

- Retrieves and joins MS2 spectra for the current feature module.
- Passes pooled MS2 fragments to AlignFragmentsEngine.
- Uses alignment parameters for intensity coverage and minimum spectra.
- Receives aligned intensity and m/z matrices plus explained-intensity fractions.
- Returns aligned matrices, explained-intensity values, spectrum count, and contributing spectrum IDs.
- Assumes retrieved MS2 data are nonempty before calling AlignFragmentsEngine.

---
## Code

```python
from __future__ import annotations

from AlignFragmentsEngine import *
from Retrieve_and_Join_ms2_for_feature import *

def align_fragments_engine(context,
                           params):
    """
    Retrieve MS2 spectra for a raw feature module and align their fragments.

    Expected context keys:
        All_FeaturesTable, Feature_module, SamplesNames, min_spectra
    """

    all_ms2, Spectra_idVec = Retrieve_and_Join_ms2_for_feature(context = context,
                                                               params = params)

    aligned_fragments_mat, aligned_fragments_mz_mat, explained_fraction_int, n_features = AlignFragmentsEngine(all_ms2 = all_ms2,
                                                                                                               Feature_module = context["Feature_module"],
                                                                                                               Intensity_to_explain = params["alignment"]["Intensity_to_explain"],
                                                                                                               min_spectra = context.get("min_spectra", params["closing"]["min_spectra"]))

    return [aligned_fragments_mat,
            aligned_fragments_mz_mat,
            explained_fraction_int,
            n_features,
            Spectra_idVec]
```
---

## Parameters

---

## Input

- [[context]]

---

## Output

- [[aligned_fragments_mat,]]

---

## Functions

- [[AlignFragmentsEngine]]
- [[Retrieve_and_Join_ms2_for_feature]]

---

## Called by

- [[clustering_spectra_with_spectral_clustering]]
