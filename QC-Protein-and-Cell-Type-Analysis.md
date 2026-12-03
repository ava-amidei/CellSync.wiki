# QC, Protein, and Cell-Type Analysis

## Quality control

`qc_compute()` adds per-cell and per-variant metrics and flags low-quality cells; `qc_plot()` saves the diagnostic figures (or `qc_plots()` returns them as ggplot objects). `qc_run()` does both.

```r
sce <- create_sce_from_h5(h5_path = h5, run_qc = TRUE)   # QC at import
# or later:
qc <- qc_run(sce, out_dir = "results/qc")
sce <- qc$sce
```

Per-cell columns added to `colData(sce)` include `cell_call_rate`, `cell_median_DP`, `cell_median_GQ`, `cell_mutated_rate`, `protein_libsize`, `cnv_libsize`, a set of `flag_*` columns, and the overall `low_quality` flag.

## Protein normalization

```r
sce <- create_sce_from_h5(h5_path = h5, include_protein = TRUE, compute_empty = TRUE)
sce <- process_protein(sce, normalization_method = "dsb")   # or "clr"
```

- **DSB** removes ambient background estimated from empty droplets. It needs `compute_empty = TRUE` at import and is usually the better choice when enough empty barcodes are present.
- **CLR** normalizes within each cell and needs no empty droplets.
- Raw counts are dominated by background and should not be used for analysis.

The normalized values are stored as a new assay in `altExp(sce, "Protein")`.

## VDJ clonotypes

`add_vdj_to_coldata()` turns the VDJ read counts into per-cell heavy and light chain calls and adds `PrimaryClonotype`, `PrimaryHeavyClonotype`, `PrimaryLightClonotype` and clonotype frequencies to `colData(sce)`. Cell classification runs this automatically when the columns are missing.

## Tumor vs. reference cells

Somatic calling and copy number both need to know which cells are tumor and which are normal (reference). `classify_cells_simple()` / `infer_cell_types()` do this in three stages:

1. **Seeds**: cells carrying the dominant (malignant) clonotype seed the tumor class; cells with no clonotype seed the reference class (change this with `vdj_reference_seed_mode`) (`seed_method = "vdj"`, the default; `"protein"` and `"variant"` are alternatives).
2. **Clusters**: cells are clustered on variant allele frequencies.
3. **Labels**: each cluster takes the label of the majority of its seeds; clusters without a clear majority become `ambiguous`.

```r
res <- classify_cells_simple(sce, write_plots = FALSE)
sce <- res$sce
table(sce$cell_classification)
```

The result is `colData(sce)$cell_classification` plus cluster labels and QC plots. `check_reference_arm()` reports whether the reference cells are numerous and clean enough to support somatic calling. `visualize_cell_types()` and `assign_cell_types()` support a manual review step when the automatic labels need checking.
