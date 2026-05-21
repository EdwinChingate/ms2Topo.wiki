## Description

Recursively expands a connected component from an adjacency list. It is used to turn local neighborhood relationships into modules of linked precursor observations or aligned fragments.

---
## Key operations

- Reads the neighbors of the current node from the adjacency list.
- Removes nodes already present in the growing module.
- Adds newly discovered neighbors to the module.
- Recursively visits each newly discovered neighbor.
- Returns the completed connected component.
- Uses a mutable default list argument, which can preserve state across calls if not handled carefully.

---
## Code

```python
from __future__ import annotations

def AdjacencyClustering(ms2_id,AdjacencyList,Module=[]):
    CurrentModule=set(AdjacencyList[ms2_id])
    CurrentModule=CurrentModule-set(Module)   
    Module=Module+list(CurrentModule)
    for ms2_id in CurrentModule: 
        Module=AdjacencyClustering(ms2_id=ms2_id,AdjacencyList=AdjacencyList,Module=Module)
    return Module
```
---

## Parameters

---

## Input

- [[AdjacencyList]]
- [[Module]]
- [[ms2_id]]

---

## Output

- [[Module]]

---

## Called by

- [[ms2_feat_modules]]
