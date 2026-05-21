## Description

Computes the within-module mean cosine similarity for each spectrum. It measures how strongly each spectrum agrees with the other spectra assigned to the same module.

---
## Key operations

- Initializes one cohesion value per node.
- Loops over modules and their member nodes.
- For modules with more than one node, averages cosine similarity to the other module members.
- Subtracts the self-similarity contribution from the module sum.
- Assigns cohesion of 1 to singleton modules.
- Returns the cohesion vector.

---
## Code

```python
from __future__ import annotations

import numpy as np

def cohesion_vector_calculator(CosineMat,
                               modules):
    """
    Compute within-module mean cosine similarity for each node.
    """

    n_nodes = len(CosineMat)
    cohesion_vector = np.zeros(n_nodes)

    for module in modules:
        for node in module:
            node_id = int(node)

            if len(module) > 1:
                cohesion_vector[node_id] = (np.sum(CosineMat[node_id, list(module)]) - 1) / (len(module) - 1)
            else:
                cohesion_vector[node_id] = 1

    return cohesion_vector
```
---

## Parameters

---

## Input

- [[CosineMat]]

---

## Output

- [[cohesion_vector]]

---

## Called by

- [[cohesion_separation_extractor]]
