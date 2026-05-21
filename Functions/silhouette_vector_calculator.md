## Description

Calculates a similarity-based silhouette vector for a proposed spectral partition. Unlike the classical distance silhouette, it compares within-module similarity against nearest external-module similarity.

---
## Key operations

- Infers the number of nodes from the cosine matrix or node-module matrix.
- Raises an error if neither similarity representation is supplied.
- Extracts cohesion, separation, and closest-module vectors.
- Computes a normalized cohesion-minus-separation score for each node.
- Assigns zero when cohesion is not positive.
- Returns the silhouette-like vector and closest-module assignments.

---
## Code

```python
from __future__ import annotations

import numpy as np
from cohesion_separation_extractor import *

def silhouette_vector_calculator(modules,
                                 CosineMat = None,
                                 nodes_modules_cosine_matrix = None,
                                 aproximate_mean_with_centroid = False):
    """
    Calculate a similarity-based silhouette vector.

    This uses cohesion and separation as similarities, not distances.
    """

    if CosineMat is not None:
        n_nodes = len(CosineMat)
    elif nodes_modules_cosine_matrix is not None:
        n_nodes = nodes_modules_cosine_matrix.shape[0]
    else:
        raise ValueError("Either CosineMat or nodes_modules_cosine_matrix must be provided.")

    cohesion_vector, separation_vector, closest_module_vector = cohesion_separation_extractor(n_nodes = n_nodes,
                                                                                              CosineMat = CosineMat,
                                                                                              modules = modules,
                                                                                              nodes_modules_cosine_matrix = nodes_modules_cosine_matrix,
                                                                                              aproximate_mean_with_centroid = aproximate_mean_with_centroid)

    silhouette_vector = np.zeros(n_nodes)

    for node_id in range(n_nodes):
        if cohesion_vector[node_id] > 0:
            silhouette_vector[node_id] = (cohesion_vector[node_id] - separation_vector[node_id]) / (1 - min([cohesion_vector[node_id], separation_vector[node_id]]))
        else:
            silhouette_vector[node_id] = 0

    return [silhouette_vector, closest_module_vector]
```
---

## Parameters

---

## Input

- [[modules]]

---

## Output

- [[silhouette_vector,closest_module_vector]]

---

## Functions

- [[cohesion_separation_extractor]]

---

## Called by

- [[CosClusteringEngine]]
- [[all_modules_silhouette_vector_summarizer]]
- [[best_merging4silhouette]]
- [[binary_modules_merging]]
- [[evaluate_n_partitions]]
- [[find_and_reassign_negative_silhouette_nodes]]
- [[k_nn_cosine_similarity_space]]
- [[leiden_clustering_space_engine]]
- [[merging_combinations_mudules_space]]
- [[silhouette_from_modules_vector]]
- [[silhouette_merging]]
- [[silhouette_vector_from_modules_vector]]
