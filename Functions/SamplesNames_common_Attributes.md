## Description

 The `SamplesNames_common_Attributes` function filters a DataFrame of sample information (`SamplesInfDF`) based on given attributes and their values. It uses `Samples_AttributesFilter` to apply the filtering based on the `AttributeList` and `attributeList`, and then returns a Pandas Index object with the indices of the filtered samples.

---
## Key operations

  
  The function calls `Samples_AttributesFilter` to get a boolean filter based on the `SamplesInfDF`, `AttributeList`, and `attributeList`.
   It extracts the index from the filtered `SamplesInfDF`.

---
## Code

``` python


```
---

## Parameters

---

## Input

- [[attributeList]]
- [[SamplesInfDF]]
- [[AttributeList]]

---

## Output

- [[0]]
- [[Index]]

---

## Functions

- [[Samples_AttributesFilter]]

---

## Called by

- [[Samples_NFeatures_Filter]]
