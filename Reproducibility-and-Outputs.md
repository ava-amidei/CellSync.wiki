# Reproducibility and Outputs

## Reproducibility principles

To make CellSync analyses reproducible:

- set `out_dir` explicitly
- save intermediate `SingleCellExperiment` objects as `.rds`
- record package version and key arguments
- avoid mixing outputs from different runs in one directory

## Typical outputs

Depending on workflow choices, CellSync can generate:

- QC plots
- annotation tables
- somatic and LOH enrichment outputs
- segmented CNV plots
- clone summary files
- patient PDF reports
- cohort summary reports

## Saving objects

```r
saveRDS(res$sce, file = file.path("mm_outputs", "sce_final.rds"))
```

The repository script `inst/scripts/run_pipeline.R` follows this pattern and saves `sce_final.rds` after `run_mm_pipeline()`.

## Validation suggestions

Before sharing results:

- confirm that expected assays and metadata were added to the `SingleCellExperiment`
- inspect QC plots for outliers
- verify that tumor or reference labels exist before CNV normalization
- confirm that somatic tables and clone outputs were written where expected
- render one report from saved outputs as an end-to-end check

## Testing

The package includes `testthat` tests under `tests/testthat/`, covering several workflows and edge cases. For development validation, run the smallest relevant subset first and expand only when needed.
