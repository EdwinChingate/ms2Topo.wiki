## Description

Writes the provenance table and consensus spectrum for one finalized feature. It preserves the link between a consensus-bearing feature and the original MS2 spectra that supported it.

---
## Key operations

- Creates a date-stamped output folder if it does not already exist.
- Extracts selected provenance columns from the feature table.
- Builds a provenance DataFrame with MS2 ID, sample ID, explained intensity, summary-table ID, and slice ID.
- Writes the provenance table to a feature-specific CSV file.
- Writes the consensus MS2 spectrum to a feature-specific CSV file.
- Uses the current working directory behavior rather than the WorkingDirectory argument in the active path.

---
## Code

```python
from __future__ import annotations

import datetime
import os
import pandas as pd

def Write_ms2ids_and_Consensus_ms2Spectra(feature_id,
                                          feature_module,
                                          consensus_spectraDF,
                                          All_FeaturesTable,
                                          WorkingDirectory = '',
                                          sample_id_col = 6,
                                          ms2_spec_id_col = 0,
                                          summ_ms2_table_id_col = 0,
                                          module_id_col = 0,
                                          explained_Int_col = 2):
    date = datetime.datetime.now()
    string_date = str(date)
    string_date = string_date[:10].replace(':', "_")
    string_date = string_date.replace(' ', "_")
    #AligningFolder = WorkingDirectory + '/Alignedms2Features' + string_date
    AligningFolder = 'Alignedms2Features' + string_date    
    if not os.path.exists(AligningFolder):
        os.mkdir(AligningFolder)
    FeatureTable = All_FeaturesTable[feature_module, :]
    feature_ms2s_table = FeatureTable[:, [ms2_spec_id_col, sample_id_col, explained_Int_col, summ_ms2_table_id_col, module_id_col]]
    feature_ms2sDF = pd.DataFrame(feature_ms2s_table,
                                  columns = ['ms2_id', 'Sample_id', 'explained_Int(%)', 'SummMS2Table_id', 'Slice_id']) 
    FeatureClusterLoc = AligningFolder +'/'+ str(int(feature_id)) + '.csv'
    feature_ms2sDF.to_csv(FeatureClusterLoc)
    consensus_spectraLoc = AligningFolder + '/Consensus_ms2-spectra_' + str(int(feature_id)) + '.csv' 
    consensus_spectraDF.to_csv(consensus_spectraLoc)
```
---

## Parameters

---

## Input

- [[feature_id]]

---

## Called by

- [[ClosingModule]]
