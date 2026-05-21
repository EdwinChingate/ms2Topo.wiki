# ms2Topo Documentation Wiki

Welcome to the **ms2Topo** documentation wiki.

ms2Topo is an MS2-first, spectral-clustering-based workflow for DDA LC-HRMS/MS data. It treats precursor *m/z* and retention time as coarse boundaries, then uses repeated MS2 evidence to reconstruct fragmentation-consistent analytical features.

This wiki documents the internal Python functions that make that workflow possible.

The main idea is:

> MS1 coordinates define an ambiguity space.  
> Fragment alignment makes repeated MS2 spectra comparable.  
> Spectral similarity reveals coherent fragmentation modules.  
> Robust consensus construction turns those modules into support-aware analytical features.

The final ms2Topo object is not a confirmed molecular identity. It is a stabilized analytical feature supported by repeated fragmentation evidence, provenance, similarity structure, and consensus-level summaries.

---

## How to use this wiki

This wiki is organized as a **function-level documentation reference**.

Each function page contains:

- a short description of the function,
- the key internal operations,
- the Python source code.

The best way to read the documentation is not alphabetically, but by following the transformation of the data through the workflow.

---

## Start here

For the general project overview, start with the repository README:

- [Repository README](https://github.com/EdwinChingate/ms2Topo)

For setup and execution, see:

- [Installation guide](https://github.com/EdwinChingate/ms2Topo/blob/main/INSTALLATION.md)
- [Example data](https://github.com/EdwinChingate/ms2Topo/tree/main/Playground/Data)

For the function-level workflow, start with:

- [[ms2_SamplesAligment]]
- [[ms2_SpectralSimilarityClustering]]
- [[ms2_FeaturesDifferences]]
- [[clustering_spectra_with_spectral_clustering]]

These functions define the main path from precursor/MS2 summary tables to final ms2Topo feature objects.

---

## Main data transformation

The workflow can be understood as a sequence of object transformations:

```text
DDA LC-HRMS/MS data
    ↓
Extracted MS2 spectra and precursor/MS2 summary tables
    ↓
m/z workload slices
    ↓
Precursor ambiguity sets
    ↓
Pooled MS2 fragment evidence
    ↓
Aligned fragment-by-spectrum matrices
    ↓
Recurrent and intensity-explaining fragment matrices
    ↓
Cosine-similarity matrices
    ↓
Spectral modules
    ↓
Consensus spectra
    ↓
Fragmentation-defined analytical features
````

Each step changes what the data means.

At the beginning, the workflow handles precursor-level observations: rows linked to precursor *m/z*, retention time, sample identity, and MS2 spectrum identity. These rows are not treated as final features. They are treated as local observations that may belong to one analyte, several related analytes, an adduct family, or a chimeric mixture.

After fragment retrieval and alignment, the workflow no longer works primarily with precursor rows. It works with fragment evidence: fragment *m/z* values, intensities, spectrum membership, sample provenance, and aligned coordinates in a shared fragment space.

After cosine similarity and spectral clustering, the workflow works with modules of spectra. These modules represent candidate fragmentation-consistent analytical objects.

After consensus construction, the workflow produces feature-level outputs: consensus spectra, provenance tables, quality summaries, and rows in the aligned feature table.

---

## Workflow stages and function pages

### 1. Top-level orchestration

These functions run the workflow across slices, modules, and feature-closing steps.

* [[ms2_SamplesAligment]]
* [[ms2_SpectralSimilarityClustering]]
* [[ms2_FeaturesDifferences]]
* [[clustering_spectra_with_spectral_clustering]]

`ms2_SamplesAligment` is the top-level entry point for the current workflow. It loops over *m/z* slices, builds slice-level contexts, calls the spectral-similarity clustering workflow, writes slice-level feature tables, and concatenates the final output.

---

### 2. Precursor ambiguity sets

These functions group precursor/MS2 observations before fragment-level evidence is evaluated.

* [[AdjacencyListFeatures]]
* [[ms2_feat_modules]]
* [[AdjacencyClustering]]

At this stage, precursor *m/z* and retention time define local neighborhoods. The workflow does not assume that each neighborhood is one molecule. Instead, it builds precursor ambiguity sets that must be resolved using MS2 evidence.

This makes chemical and algorithmic sense because DDA precursor neighborhoods can contain co-eluting ions, adducts, in-source fragments, repeated acquisitions, and chimeric spectra.

---

### 3. MS2 retrieval and fragment pooling

These functions retrieve the spectra associated with a precursor ambiguity set and prepare the fragment-level evidence.

* [[Retrieve_and_Join_ms2_for_feature]]

This stage shifts the workflow from precursor-level rows to fragment-level observations. The resulting pooled table carries fragment *m/z*, fragment intensity, spectrum identity, sample provenance, and the metadata needed to connect each fragment back to the original MS2 event.

---

### 4. Fragment alignment

These functions convert irregular MS2 peak lists into a shared fragment coordinate system.

* [[align_fragments_engine]]
* [[AlignFragmentsEngine]]
* [[AdjacencyList_ms2Fragments]]
* [[AligniningFragments_in_Feature]]

Raw MS2 spectra are not naturally comparable vectors. They are irregular lists of fragment *m/z* and intensity pairs. Slight mass shifts, missing fragments, variable intensity, and acquisition noise mean that the same latent fragment may appear at slightly different measured *m/z* values across spectra.

Fragment alignment solves the representational problem. It groups fragment observations by *m/z* proximity and maps them into aligned fragment-by-spectrum matrices.

The main aligned objects are:

* `AlignedFragmentsMat`: fragment intensity matrix.
* `AlignedFragments_mz_Mat`: fragment *m/z* matrix.
* rows: aligned fragment groups.
* columns: spectra within the current ambiguity set.

This step is mathematically necessary because cosine similarity requires spectra to share the same coordinate system.

---

### 5. Recurrence-aware fragment filtering

These functions reduce the aligned fragment matrix to the fragments most useful for feature construction.

* [[minimalAlignedFragmentsMat]]
* [[minimalSpectrum]]

The workflow does not keep every detected fragment. It selects fragments that explain a target fraction of spectral intensity while favoring fragments that recur across enough spectra.

This makes statistical sense because DDA spectra are sparse and partially replicated. Some fragments are real but intermittent. Others are low-support noise or transient chimeric contamination. Recurrence-aware filtering tries to preserve the stable fragmentation backbone without treating every isolated peak as equally informative.

---

### 6. Spectral similarity

These functions compute and summarize pairwise similarity between spectra.

* [[CosineMatrix]]
* [[IntramoduleSimilarityCalc]]
* [[IntramoduleCosineStats]]
* [[FlatMatrix_woDiag]]

`CosineMatrix` converts the aligned fragment matrix into a pairwise spectrum-by-spectrum similarity matrix. In this space, each node is an MS2 spectrum and each edge weight reflects similarity in aligned fragment space.

Cosine similarity is used here as a transparent measure of analytical coherence. It is not treated as proof of chemical identity. A high cosine score means that spectra share aligned fragment evidence; it does not prove that they came from the same molecule.

---

### 7. Spectral clustering and partition evaluation

These functions estimate and apply spectral partitions inside each precursor ambiguity set.

* [[sklearn_spectral_modules_from_cosine_matrix]]
* [[estimate_k_by_resampled_spectral_clustering]]
* [[retrieve_random_aligned_fragments]]
* [[evaluate_n_partitions]]

At this stage, ms2Topo asks whether an ambiguity set contains one coherent fragmentation pattern or several separable spectral modules.

Spectral clustering is appropriate because MS2 similarity structures are often non-convex. Chimeric spectra can form bridges between otherwise distinct groups, and local threshold methods can either split real structure too aggressively or merge distinct spectral populations too easily.

The clustering stage carries strong interpretive weight: the accepted partition determines which spectra are allowed to contribute to the same consensus feature.

---

### 8. Cohesion, separation, and silhouette-like quality summaries

These functions evaluate the quality of spectral modules.

* [[nodes_modules_cosine_similarity]]
* [[nodes2centroids_cohesion_approximation]]
* [[cohesion_vector_calculator]]
* [[separation_vector_calculator]]
* [[cohesion_separation_extractor]]
* [[silhouette_vector_calculator]]
* [[module_silhouette_vector_summarizer]]
* [[all_modules_silhouette_vector_summarizer]]

The workflow computes similarity-based cohesion and separation. Cohesion describes how similar a spectrum is to its assigned module. Separation describes how similar it is to the closest external module.

This is similar in spirit to silhouette analysis, but it is adapted to similarity values rather than distance values. The result is a set of quality indicators that helps users inspect whether a spectral module is internally coherent and externally separated.

These summaries are important because ms2Topo does not only output features. It also outputs evidence about how well each feature is supported.

---

### 9. Consensus spectra and feature closing

These functions convert accepted spectral modules into final feature objects and output files.

* [[ConsensusFragment]]
* [[ConsensusSpectra]]
* [[MostIntenseFragmentNorm]]
* [[FeatureModuleStats]]
* [[ClosingModule]]
* [[Write_ms2ids_and_Consensus_ms2Spectra]]
* [[Update_ids_FeatureModules]]

Consensus construction is the final stabilization step. Instead of selecting one representative scan or taking a naïve average, ms2Topo summarizes repeated fragment evidence using robust statistics such as medians, percentiles, support counts, and dispersion measures.

The final objects include:

* consensus MS2 spectra,
* feature-level provenance,
* module quality summaries,
* precursor *m/z* and retention-time statistics,
* sample occurrence metadata,
* rows in the aligned feature table.

The consensus spectrum is a statistical summary of repeated MS2 evidence. It is not a literal scan and not a confirmed chemical structure.

---

## How to interpret the final feature table

The final ms2Topo feature table should be read as a descriptor-rich analytical feature table.

Each row represents a fragmentation-defined feature object. A row may carry:

* precursor *m/z* summaries,
* retention-time summaries,
* number of supporting spectra,
* number of supporting samples,
* internal similarity statistics,
* cohesion/separation summaries,
* explained-intensity information,
* sample-level occurrence metadata,
* links to consensus spectra and provenance files.

At the current prototype stage, sample columns should be interpreted primarily as occurrence or support metadata, not as a finished quantitative abundance matrix.

---

## Scientific scope

ms2Topo is useful for workflows where repeated MS2 evidence matters, especially:

* DDA LC-HRMS/MS,
* metabolomics,
* non-target screening,
* precursor ambiguity,
* chimericity-aware feature construction,
* isomer-rich or structurally complex datasets,
* consensus-level MS2 representation before downstream annotation.

ms2Topo does not identify molecules by itself. It reconstructs fragmentation-consistent analytical features. Final chemical identification still requires downstream annotation, library matching, expert interpretation, and, when possible, validation with reference standards.

---

## Current status

ms2Topo is a research prototype under active development.

The workflow is public, documented, and testable, but the codebase is still evolving. Important current priorities include:

* improving package structure,
* stabilizing input and output schemas,
* documenting the `params` dictionary more completely,
* integrating chromatographic evidence more directly,
* improving benchmarking,
* clarifying edge cases and error handling,
* expanding examples for external datasets.

---

## Release and citation

The first public research release of ms2Topo is archived on Zenodo:

* Zenodo record: [https://zenodo.org/records/20320152](https://zenodo.org/records/20320152)
* GitHub repository: [https://github.com/EdwinChingate/ms2Topo](https://github.com/EdwinChingate/ms2Topo)

If you use ms2Topo in research, please cite the archived release and the GitHub repository.

---

## Maintainer

**Edwin Chingate**
Colombia

ms2Topo emerged from doctoral research on microbial transformation of pharmaceutical compounds using LC-HRMS/MS. The project grew from a recurring observation: repeated DDA spectra can carry structural information that is often lost when they are treated only as redundancy.

For questions, feedback, collaborations, or testing on new datasets:

* Email: [edwinchingate@gmail.com](mailto:edwinchingate@gmail.com)
* LinkedIn: [https://www.linkedin.com/in/edwinchingate/](https://www.linkedin.com/in/edwinchingate/)


