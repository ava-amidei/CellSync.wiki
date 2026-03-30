# CNV and Clone Inference

## Copy-number analysis

The primary CNV workflow is driven by `calculate_SC_CN_PaperMethod_Centered()`. It computes copy-number values from Mission Bio CNV data and stores results in alternative experiments such as `CNV` and `CNV_arm`.

Related helpers include:

- `add_gc_content_to_cnv()`
- `plot_sc_segmented_cnv_profile()`
- `cohort_cnv()`
- `cohort_cnv_report()`

## CNV prerequisites

For the core CNV workflow, you typically need:

- a CNV alternative experiment imported from the H5 file
- a valid counts assay, often `read_counts`
- a tumor or reference class column used for normalization

## Clone inference

Clone workflows are centered on:

- `infer_clones()`
- `infer_clones_simple()`
- `clone_feature_table()`
- `build_clone_table()`
- `write_tap_clone_summary()`

The package documentation indicates that clone inference is usually run after somatic and CNV analysis, because those steps provide the biological context needed for stable clone interpretation.

## Typical pattern

```r
sce <- calculate_SC_CN_PaperMethod_Centered(
  sce,
  counts_assay = "read_counts",
  sample_col = "Sample",
  ref_col_norm = "cell_classification",
  ref_val_norm = "reference"
)

clone_res <- infer_clones(
  sce,
  out_dir = "clones_demo"
)
```

## Common outputs

- step-level CSV files
- circle plot summaries when enabled
- per-cell clone assignments in `colData(sce)`
- clone information lists returned by the inference function
