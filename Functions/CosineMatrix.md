## Description

Computes a vectorized pairwise cosine-similarity matrix from an aligned fragment-by-spectrum matrix. This converts aligned MS2 evidence into a transparent affinity structure for clustering and quality assessment.

---
## Key operations

- Extracts spectrum intensity columns from the aligned fragment matrix.
- Computes all pairwise dot products with matrix multiplication.
- Computes Euclidean norms for every spectrum vector.
- Builds the outer product of norms as the cosine denominator.
- Divides dot products by valid denominators while avoiding zero-norm divisions.
- Returns the square cosine-similarity matrix.

---
## Code

```python
from __future__ import annotations

import numpy as np

def CosineMatrix(AlignedFragmentsMat,
                 N_features,
                 dtype = np.float32):
    """
    Fast vectorized cosine matrix.

    Rows of AlignedFragmentsMat are aligned fragments.
    Column 0 is fragment m/z.
    Columns 1..N_features are spectra.
    """

    spectra_mat = np.asarray(AlignedFragmentsMat[:, 1:N_features + 1],
                             dtype=dtype)

    dot_mat = spectra_mat.T @ spectra_mat

    norms = np.sqrt(np.sum(spectra_mat * spectra_mat,
                           axis=0))

    denom = np.outer(norms,
                     norms)

    CosineMat = np.zeros_like(dot_mat,
                              dtype=dtype) 

    valid = denom > 0

    CosineMat[valid] = dot_mat[valid] / denom[valid] 


    return CosineMat

```
---

## Parameters

---

## Input

- [[AlignedFragmentsMat]]

---

## Output

- [[CosineMat]]

---

## Called by

- [[CosClusteringEngine]]
- [[centroid_modules_extraction]]
- [[cluster_ms2_centroids]]
- [[clustering_spectra_with_spectral_clustering]]
- [[k_nn_cosine_similarity_space]]
- [[piling_up_consensus_ms2_spectra]]
- [[retrieve_random_aligned_fragments]]
