## Description

Runs scikit-learn spectral clustering on a precomputed cosine-similarity matrix and returns spectrum modules. It uses the cosine matrix as an affinity graph, with small numerical regularization applied only for spectral computation.

---
## Key operations

- Handles empty input by returning an empty object array.
- Returns a single full module when one cluster is requested and it meets min_nodes.
- Caps the requested number of clusters at the number of nodes.
- Copies the cosine matrix into an affinity matrix and adds a small epsilon.
- Symmetrizes the affinity matrix.
- Optionally clips negative affinities and sets the diagonal to one.
- Fits SpectralClustering with a precomputed affinity matrix.
- Converts cluster labels into sets of node IDs.
- Filters out modules smaller than min_nodes.

---
## Code

```python
from __future__ import annotations
from sklearn.cluster import SpectralClustering
import numpy as np


def sklearn_spectral_modules_from_cosine_matrix(cosine_matrix,
                                                n_clusters,
                                                min_nodes = 3,
                                                assign_labels = 'discretize',
                                                random_state = 0,
                                                clip_negative = True,
                                                unit_diagonal = True,
                                                spectral_eps = 1e-10):
    """
    Run spectral clustering from a precomputed cosine matrix.

    The input cosine_matrix should remain the observed biological/MS2
    similarity matrix. spectral_eps is only a numerical regularizer for
    the spectral affinity matrix.    
    """

    n_nodes = len(cosine_matrix)

    if n_nodes == 0:
        return np.array([],
                        dtype = object)

    if n_clusters <= 1:
        module = set(range(n_nodes))

        if len(module) >= min_nodes:
            return np.array([module],
                            dtype = object)

        return np.array([],
                        dtype = object)

    n_clusters = min(int(n_clusters),
                     n_nodes)

    affinity_matrix = np.array(cosine_matrix,
                               dtype = float).copy() + spectral_eps

    affinity_matrix = (affinity_matrix + affinity_matrix.T) / 2

    if clip_negative:
        affinity_matrix[affinity_matrix < 0] = 0

    if unit_diagonal:
        np.fill_diagonal(affinity_matrix,
                         1)

    spectral_model = SpectralClustering(n_clusters = n_clusters,
                                        affinity = 'precomputed',
                                        assign_labels = assign_labels,
                                        random_state = random_state)

    labels = spectral_model.fit_predict(affinity_matrix)

    modules = []

    for module_id in range(n_clusters):
        module = set(np.where(labels == module_id)[0].astype(int).tolist())

        if len(module) >= min_nodes:
            modules.append(module)

    return np.array(modules,
                    dtype = object)

```
---

## Parameters

---

## Input

- [[cosine_matrix]]

---

## Output

- [[np.array,]]
- [[np.arraymodule,]]
- [[np.arraymodules,]]

---

## Called by

- [[CosClusteringEngine]]
- [[clustering_spectra_with_spectral_clustering]]
- [[evaluate_n_partitions]]
