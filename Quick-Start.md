# Quick Start

## Minimal single-sample example

```r
library(SCynergy)

res <- run_mm_pipeline(
  h5_dir = "path/to/mission_bio_h5_or_dir",
  out_dir = "mm_outputs",
  run_qc = TRUE,
  run_cnv = TRUE,
  run_somatic = TRUE,
  run_clones = TRUE
)

sce <- res$sce
```

## Import data only

```r
sce <- create_sce_from_h5(
  h5_path = "path/to/sample.h5",
  include_protein = TRUE,
  compute_empty = TRUE,
  run_qc = FALSE
)
```

## Somatic and LOH classification

```r
som_res <- classify_variants_and_collect(
  sce,
  sample_col = "Sample",
  exclude_intronic = TRUE
)
```

## Clone inference

```r
clone_res <- infer_clones(
  sce,
  out_dir = "clones_output"
)
```

## Included example data

The introductory vignette uses the package example file:

```r
h5_path <- system.file("extdata", "TAP-0000.h5", package = "SCynergy")
```

## What to read next

- [Data Requirements and Object Model](Data-Requirements-and-Object-Model)
- [Single-Sample Pipeline](Single-Sample-Pipeline)
- [Cohort Workflows](Cohort-Workflows)
