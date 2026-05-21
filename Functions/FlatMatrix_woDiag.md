## Description

Flattens a square matrix while excluding diagonal values. It is used to summarize pairwise intramodule similarities without including self-similarity.

---
## Key operations

- Initializes an empty list.
- Loops over all row and column positions in an n-by-n matrix.
- Appends matrix values only when row and column differ.
- Returns the off-diagonal values as a flat list.

---
## Code

```python
from __future__ import annotations

import numpy as np

def FlatMatrix_woDiag(matrix,
                      n):
    FlatMatrix = []
    for row in np.arange(n):
        for col in np.arange(n):
            if row != col:
                FlatMatrix.append(matrix[row,col])
    return FlatMatrix
```
---

## Parameters

---

## Input

- [[matrix]]

---

## Output

- [[FlatMatrix]]

---

## Called by

- [[IntramoduleAverageCosineSimmilarity]]
- [[IntramoduleCosineStats]]
