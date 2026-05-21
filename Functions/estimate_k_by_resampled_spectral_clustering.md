## Description

Estimates the number of spectral modules using repeated random subsampling and silhouette-based model selection. It chooses the smallest plausible k whose performance falls within an uncertainty band around the best mean silhouette.

---
## Key operations

- Reads the aligned fragment matrix, maximum k, and sampling size from context.
- Reads resampling and selection parameters from params.
- Caps sampling size and cluster count based on available spectra.
- Initializes a silhouette evaluation matrix with NaN values.
- Repeatedly samples spectra and computes sampled cosine matrices.
- Evaluates candidate k values for every resampling iteration.
- Stores modules and sampled spectrum IDs from each iteration.
- Computes mean and standard deviation of silhouette scores across iterations.
- Finds the best mean silhouette and its uncertainty range.
- Selects the smallest k whose upper performance band reaches the lower band of the best k.
- Returns selected n_clusters and resampling evidence.

---
## Code

```python
from __future__ import annotations

import numpy as np
from evaluate_n_partitions import *
from retrieve_random_aligned_fragments import *

def estimate_k_by_resampled_spectral_clustering(context,
                                                params):
    """
    Estimate the number of spectral partitions using repeated random subsampling.

    Expected context keys:
        aligned_fragments_mat, max_n_clusters, current_sampling_size

    Returns:
        n_clusters
        all_modules_by_iteration
        sampled_spectra_by_iteration
    """

    aligned_fragments_mat = context["aligned_fragments_mat"]
    max_n_clusters = context["max_n_clusters"]
    current_sampling_size = context["current_sampling_size"]

    n_iterations = params["clustering"]["SamplingTimes"]
    std_times = params["clustering"].get("std_times", 1)
    random_state = params["clustering"].get("random_state", 0)

    n_spectra = aligned_fragments_mat.shape[1] - 1

    if n_spectra < current_sampling_size:
        current_sampling_size = n_spectra
        n_iterations = 1

    max_n_clusters = min(current_sampling_size // 3,
                         max_n_clusters) #3
    max_n_clusters = max(max_n_clusters,
                         1)

    rng = np.random.default_rng(random_state)

    silhouette_evaluation_matrix = np.full((n_iterations, max_n_clusters),
                                            np.nan)

    all_modules_by_iteration = []
    sampled_spectra_by_iteration = []

    for iteration in range(n_iterations):
        cosine_matrix, current_sample_aligned_fragments_mat, sampled_spectrum_ids = retrieve_random_aligned_fragments(aligned_fragments_mat = aligned_fragments_mat,
                                                                                                                      current_sampling_size = current_sampling_size,
                                                                                                                      rng = rng)

        evaluation_context = {
            "silhouette_evaluation_matrix": silhouette_evaluation_matrix,
            "cosine_matrix": cosine_matrix,
            "max_n_clusters": max_n_clusters,
            "iteration": iteration,
        }

        silhouette_evaluation_matrix, modules_by_k = evaluate_n_partitions(context = evaluation_context,
                                                                           params = params)

        all_modules_by_iteration.append(modules_by_k)
        sampled_spectra_by_iteration.append(sampled_spectrum_ids)

    mean_silhouette_by_k = np.nanmean(silhouette_evaluation_matrix,
                                      axis = 0)
    std_silhouette_by_k = np.nanstd(silhouette_evaluation_matrix,
                                     axis = 0)
    top_mean_silhouette_by_k = mean_silhouette_by_k + std_times * std_silhouette_by_k

    best_silhouette_k = int(np.nanargmax(mean_silhouette_by_k))
    best_silhouette = mean_silhouette_by_k[best_silhouette_k]
    best_silhouette_std = std_silhouette_by_k[best_silhouette_k]
    low_best_silhouette = best_silhouette - best_silhouette_std * std_times
    plausible_k = np.where(top_mean_silhouette_by_k >= low_best_silhouette)[0]
    n_clusters = np.min(plausible_k) + 1

    return [n_clusters,
            all_modules_by_iteration,
            sampled_spectra_by_iteration]
```
---

## Parameters

---

## Input

- [[context]]

---

## Output

- [[n_clusters,]]

---

## Functions

- [[evaluate_n_partitions]]
- [[retrieve_random_aligned_fragments]]

---

## Called by

- [[clustering_spectra_with_spectral_clustering]]
