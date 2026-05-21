## Description

Evaluates candidate numbers of spectral clusters for one cosine matrix using the mean similarity-based silhouette score. It stores both the scores and the modules produced for each candidate k.

---
## Key operations

- Reads the evaluation matrix, cosine matrix, maximum k, and iteration index from context.
- Reads clustering parameters such as min_nodes, assign_labels, and random_state.
- Validates that the cosine matrix contains at least one node.
- Caps the maximum number of clusters at the number of nodes.
- Evaluates the one-module partition as the baseline.
- Runs spectral clustering for k from 2 to max_n_clusters.
- Computes the mean similarity-based silhouette for each k.
- Stores modules for each k in a dictionary.
- Returns the updated evaluation matrix and modules-by-k dictionary.

---
## Code

```python
from __future__ import annotations

import numpy as np
from silhouette_vector_calculator import *
from sklearn_spectral_modules_from_cosine_matrix import *

def evaluate_n_partitions(context,
                          params):
    """
    Evaluate k = 1..max_n_clusters for a cosine matrix using mean silhouette.

    Expected context keys:
        silhouette_evaluation_matrix, cosine_matrix, max_n_clusters, iteration
    """

    silhouette_evaluation_matrix = context["silhouette_evaluation_matrix"]
    cosine_matrix = context["cosine_matrix"]
    max_n_clusters = context["max_n_clusters"]
    iteration = context["iteration"]

    min_nodes = params["clustering"].get("min_nodes", 1)
    assign_labels = params["clustering"].get("assign_labels", "discretize")
    random_state = params["clustering"].get("random_state", 0)

    n_nodes = cosine_matrix.shape[0]

    if n_nodes < 1:
        raise ValueError("cosine_matrix must contain at least one node.")

    max_n_clusters = min(int(max_n_clusters),
                         n_nodes)

    max_n_clusters = max(max_n_clusters,
                         1)

    modules_by_k = {}

    one_module_partition = np.array([set(range(n_nodes))],
                                    dtype = object)

    silhouette_vector, closest_module_vector = silhouette_vector_calculator(CosineMat = cosine_matrix,
                                                                            modules = one_module_partition)

    silhouette_evaluation_matrix[iteration, 0] = np.mean(silhouette_vector)
    modules_by_k[1] = one_module_partition

    for n_clusters in range(2, max_n_clusters + 1):
        modules = sklearn_spectral_modules_from_cosine_matrix(cosine_matrix = cosine_matrix,
                                                              n_clusters = n_clusters,
                                                              min_nodes = min_nodes,
                                                              assign_labels = assign_labels,
                                                              random_state = random_state)

        silhouette_vector, closest_module_vector = silhouette_vector_calculator(modules = modules,
                                                                                CosineMat = cosine_matrix)

        silhouette_evaluation_matrix[iteration, n_clusters - 1] = np.mean(silhouette_vector)
        modules_by_k[n_clusters] = modules

    return [silhouette_evaluation_matrix,
            modules_by_k]
```
---

## Parameters

---

## Input

- [[context]]

---

## Output

- [[silhouette_evaluation_matrix,]]

---

## Functions

- [[silhouette_vector_calculator]]
- [[sklearn_spectral_modules_from_cosine_matrix]]

---

## Called by

- [[estimate_k_by_resampled_spectral_clustering]]
