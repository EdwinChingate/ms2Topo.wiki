## Description

Extracts cohesion, separation, and closest-module information for one proposed spectral partition. It acts as the shared preparation step for the similarity-based silhouette calculation.

---
## Key operations

- Handles the single-node case by assigning cohesion of 1.
- Computes cohesion from centroid/module approximation when requested.
- Otherwise computes cohesion from the full pairwise cosine matrix.
- Computes separation and closest external modules when more than one module exists.
- Assigns zero separation and closest-module IDs when only one module exists.
- Returns cohesion, separation, and closest-module vectors.

---
## Code

```python
from __future__ import annotations

import numpy as np
from cohesion_vector_calculator import *
from nodes2centroids_cohesion_approximation import *
from separation_vector_calculator import *

def cohesion_separation_extractor(n_nodes,
                                  modules,
                                  CosineMat = None,
                                  nodes_modules_cosine_matrix = None,
                                  aproximate_mean_with_centroid = False):
    """
    Extract cohesion, separation, and closest-module vectors for a partition.
    """

    if n_nodes == 1:
        cohesion_vector = np.array([1])

    elif aproximate_mean_with_centroid:
        cohesion_vector, nodes_modules_cosine_matrix = nodes2centroids_cohesion_approximation(nodes_modules_cosine_matrix = nodes_modules_cosine_matrix)

    else:
        cohesion_vector = cohesion_vector_calculator(CosineMat = CosineMat,
                                                     modules = modules)

    if len(modules) > 1:
        separation_vector, closest_module_vector = separation_vector_calculator(CosineMat = CosineMat,
                                                                                modules = modules,
                                                                                aproximate_mean_with_centroid = aproximate_mean_with_centroid,
                                                                                nodes_modules_cosine_matrix = nodes_modules_cosine_matrix)
    else:
        separation_vector = np.zeros(n_nodes)
        closest_module_vector = np.zeros(n_nodes).astype(int)

    return [cohesion_vector, separation_vector, closest_module_vector]
```
---

## Parameters

---

## Input

- [[n_nodes]]

---

## Output

- [[cohesion_vector,separation_vector,closest_module_vector]]

---

## Functions

- [[cohesion_vector_calculator]]
- [[nodes2centroids_cohesion_approximation]]
- [[separation_vector_calculator]]

---

## Called by

- [[silhouette_vector_calculator]]
