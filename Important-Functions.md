# Function Reference

This page groups the most important exported functions by workflow stage. For detailed argument-level documentation, use the package help pages and `docs/function_inventory.md`.

## Import and object construction

- `create_sce_from_h5()`: import Mission Bio H5 data into `SingleCellExperiment`
- `standardize_sce_variants_to_hg38()`: liftover variant coordinates to hg38
- `write_annovar_input()`: export variant coordinates for ANNOVAR

## Quality control

- `qc_compute()`
- `qc_plots()`
- `qc_plot()`
- `qc_run()`

## Annotation and variant interpretation

- `annotate_variants_basic()`
- `add_annovar_annotations()`
- `classify_variants_and_collect()`
- `make_variant_enrichment_plot()`

## Protein, VDJ, and cell identity

- `process_protein()`
- `add_vdj_to_coldata()`
- `infer_cell_types()`
- `assign_cell_types()`
- `visualize_cell_types()`
- `plot_protein_umap_panel()`

## Copy number and structure

- `calculate_SC_CN_PaperMethod_Centered()`
- `add_gc_content_to_cnv()`
- `plot_sc_segmented_cnv_profile()`

## Clones and co-mutation

- `infer_clones()`
- `infer_clones_simple()`
- `clone_feature_table()`
- `build_clone_table()`
- `comutation_table()`
- `comutation_plot()`

## Single-sample wrappers

- `run_mm_pipeline()`
- `make_patient_report()`
- `render_patient_report()`

## Cohort wrappers

- `cohort_import_h5()`
- `cohort_qc()`
- `cohort_process_protein()`
- `cohort_assign_cell_types()`
- `cohort_cnv()`
- `cohort_somatic()`
- `cohort_clones()`
- `cohort_report_all()`
- `cohort_oncoprint()`

## Additional documentation sources

- package README
- introductory vignette `vignettes/intro-scynergy.Rmd`
- function inventory `docs/function_inventory.md`
- generated `man/` pages
