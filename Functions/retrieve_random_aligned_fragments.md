## Description

Randomly samples spectrum columns from an aligned fragment matrix and computes the cosine matrix for the sampled spectra. It supports resampling-based estimation of the number of spectral modules.

---
## Key operations

- Creates a random number generator when none is provided.
- Counts fragments and spectra in the aligned matrix.
- Validates that at least one spectrum column exists.
- Caps and floors the requested sampling size within valid bounds.
- Samples spectrum IDs without replacement.
- Builds a smaller aligned matrix that preserves the fragment m/z column.
- Copies selected spectrum intensity columns into the sampled matrix.
- Computes a cosine-similarity matrix for the sampled spectra.
- Returns the sampled cosine matrix, sampled aligned matrix, and sampled spectrum IDs.

---
## Code

```python
from __future__ import annotations

import numpy as np
from CosineMatrix import *

def retrieve_random_aligned_fragments(aligned_fragments_mat,
                                      current_sampling_size,
                                      rng = None):
    """
    Sample spectra from an aligned-fragment matrix and compute their cosine matrix.
    """

    if rng is None:
        rng = np.random.default_rng()

    n_fragments = aligned_fragments_mat.shape[0]
    n_spectra = aligned_fragments_mat.shape[1] - 1

    if n_spectra < 1:
        raise ValueError("aligned_fragments_mat must contain at least one spectrum column after the m/z column.")

    current_sampling_size = min(int(current_sampling_size),
                                n_spectra)

    current_sampling_size = max(current_sampling_size,
                                1)

    sampled_spectrum_ids = rng.choice(np.arange(n_spectra),
                                      size = current_sampling_size,
                                      replace = False).tolist()

    current_sample_aligned_fragments_mat = np.full((n_fragments, current_sampling_size + 1),
                                                   np.nan)

    current_sample_aligned_fragments_mat[:, 0] = aligned_fragments_mat[:, 0]
    current_sample_aligned_fragments_mat[:, 1:] = aligned_fragments_mat[:, np.array(sampled_spectrum_ids) + 1].copy()

    cosine_matrix = CosineMatrix(AlignedFragmentsMat = current_sample_aligned_fragments_mat,
                                 N_features = current_sampling_size)

    return [cosine_matrix,
            current_sample_aligned_fragments_mat,
            sampled_spectrum_ids]


# In[5]:
```
---

## Parameters

---

## Input

- [[aligned_fragments_mat]]

---

## Output

- [[cosine_matrix,]]

---

## Functions

- [[CosineMatrix]]

---

## Called by

- [[estimate_k_by_resampled_spectral_clustering]]
