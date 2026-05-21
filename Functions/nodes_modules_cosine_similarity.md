## Description

Computes the mean cosine similarity between every spectrum node and every spectral module. It converts a spectrum-by-spectrum cosine matrix into a node-by-module similarity matrix used to estimate separation from alternative modules.

---
## Key operations

- Counts the number of nodes and modules.
- Initializes a node-by-module cosine-similarity matrix.
- For each node and module, assigns -1 when the node belongs to that module.
- For external modules, computes the mean cosine similarity between the node and all spectra in the module.
- Returns the node-by-module matrix and the node count.

---
## Code

```python
from __future__ import annotations

import numpy as np

def nodes_modules_cosine_similarity(CosineMat,
                                    modules):
    """
    Compute the mean cosine similarity between every node and every module.

    The similarity between a node and its own module is marked as -1 so this
    matrix can be used directly for nearest-other-module separation.
    """

    n_nodes = len(CosineMat)
    n_modules = len(modules)
    nodes_modules_cosine_matrix = np.zeros((n_nodes, n_modules))

    for node_id in range(n_nodes):
        for module_id in range(n_modules):
            module = modules[module_id]

            if int(node_id) in module:
                nodes_modules_cosine_matrix[node_id, module_id] = -1
            else:
                nodes_modules_cosine_matrix[node_id, module_id] = np.mean(CosineMat[node_id, list(module)])

    return [nodes_modules_cosine_matrix, n_nodes]
```
---

## Parameters

---

## Input

- [[CosineMat]]

---

## Output

- [[nodes_modules_cosine_matrix,n_nodes]]

---

## Called by

- [[separation_vector_calculator]]
