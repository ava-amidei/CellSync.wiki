# Cohort Workflows

For many samples, CellSync runs each step across a folder of per-sample `.rds` files. Every `cohort_*` step reads the previous step's folder, writes one `.rds` per sample to its own folder, skips samples that are already done (unless `overwrite = TRUE`), and returns a table with `sample_id`, `input_path`, `output_path`, `status`, and `error`, so one failing sample does not stop the run.

## Steps

```r
library(CellSync)
res <- "results"

cohort_import_h5("path/to/h5_files", out_dir = file.path(res, "01_import"))
cohort_qc(import_dir = file.path(res, "01_import"), out_dir = file.path(res, "02_qc"))

# optional per-sample processing, each reading the QC'd objects
cohort_annotate_variants(qc_dir = file.path(res, "02_qc"), out_dir = file.path(res, "02_annotated"))
cohort_process_protein(qc_dir = file.path(res, "02_qc"), out_dir = file.path(res, "02_protein"))
cohort_add_vdj(qc_dir = file.path(res, "02_qc"), out_dir = file.path(res, "02_vdj"))

# tumor vs. reference cells
cohort_visualize_cell_types(qc_dir = file.path(res, "02_qc"),
                            out_dir = file.path(res, "02_cell_types_visualization"))
cohort_assign_cell_types(vis_dir = file.path(res, "02_cell_types_visualization"),
                         out_dir = file.path(res, "02_cell_types"))

# copy number, somatic calls, clones
cohort_cnv(qc_dir = file.path(res, "02_cell_types"), out_dir = file.path(res, "03_cnv"))
cohort_somatic(cnv_dir = file.path(res, "03_cnv"), out_dir = file.path(res, "04_somatic"))
cohort_clones(somatic_dir = file.path(res, "04_somatic"), out_dir = file.path(res, "05_clones"))
```

The folder names above are the defaults, so the folder arguments can be left out if you set `options(cellsync.results_dir = "results")` first. `cohort_cnv()` reads the cell-typed objects in `02_cell_types`, because the reference cells are its copy-number baseline.

`cohort_rescue_recluster()` re-runs clustering for samples whose cell classification needs another pass. `check_reference_arm()` flags samples whose reference cells are too few or too contaminated to support somatic calling.

## Cohort reports

Each report reads the step folders and writes tables and figures:

| Function | Reads | Produces |
|---|---|---|
| `cohort_qc_report()` | `import_dir`, `qc_dir`, `celltypes_dir` | QC summary table and plots |
| `cohort_cnv_report()` | `cnv_dir` | Cohort copy-number heatmaps and tables |
| `cohort_genotype_protein_report()` | `somatic_dir`, `clones_dir` | Genotype-protein associations |
| `cohort_clone_report()` | `clones_dir` | Clone composition across samples |
| `cohort_oncoprint()` / `cohort_oncoprint_autodiscover()` | somatic results | Cohort oncoprint |
| `cohort_clone_feature_table()` | `clones_dir` | One combined clone-level feature table |

```r
cohort_cnv_report(cnv_dir = file.path(res, "03_cnv"), out_dir = file.path(res, "cohort_report", "02_cnv"))
cohort_clone_report(clones_dir = file.path(res, "05_clones"), out_dir = file.path(res, "cohort_report", "04_clones"))
```

`cohort_report_all()` runs the QC, CNV, genotype-protein and clone reports in one call, reading the step folders above and writing to `cohort_report/`:

```r
cohort_report_all(results_dir = res)
```

To point one report at a different folder, pass it by name, e.g. `cohort_report_all(results_dir = res, cnv_dir = "other/cnv")`. Results folders from older CellSync versions that used unnumbered names (`cnv/`, `somatic/`, `clones/`, `cell_types/`) are still found.

## Command-line script

`inst/scripts/missionbio_cohort_steps.R` runs the cohort steps from the shell, which is convenient on a cluster:

```bash
Rscript missionbio_cohort_steps.R --input path/to/h5_files --results results
```

Add `--dry-run` to list what would run without running it. Find the script with `system.file("scripts", "missionbio_cohort_steps.R", package = "CellSync")`.
