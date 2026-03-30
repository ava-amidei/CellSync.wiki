# Installation and Setup

## Install from GitHub

```r
# install.packages("remotes")
remotes::install_github("ava-amidei/SCYNERGY")
```

## Local installation

From the package root:

```bash
R CMD INSTALL .
```

For active development:

```r
# install.packages("devtools")
devtools::load_all()
```

## R version

SCynergy depends on R `>= 4.1.0`.

## Core dependencies

The package imports a standard Bioconductor and tidyverse-oriented stack, including:

- `SingleCellExperiment`
- `SummarizedExperiment`
- `GenomicRanges`
- `VariantAnnotation`
- `DNAcopy`
- `Matrix`
- `ggplot2`
- `dplyr`
- `uwot`
- `rhdf5`

Optional functionality uses suggested packages such as `rmarkdown`, `shiny`, `org.Hs.eg.db`, and `BSgenome.Hsapiens.UCSC.hg38`.

## External tools and optional resources

Some workflows require additional external resources:

- ANNOVAR integration requires access to an ANNOVAR database directory and compatible annotation files.
- Liftover to hg38 requires a chain file via `chain_path` or `chain_url`.
- PDF report rendering requires `rmarkdown`.
- The Shiny interface requires `shiny`, `plotly`, and `bslib`.

## Recommended project setup

- Keep raw Mission Bio `.h5` files outside the package source tree.
- Set `out_dir` explicitly for every analysis run.
- Use one output directory per sample or cohort run.
- Save intermediate `SingleCellExperiment` objects as `.rds` files for reproducibility.

## Default output locations

If `out_dir` is not provided:

- `run_mm_pipeline()` writes to `~/scynergy_results/mm_pipeline_outputs`
- cohort helpers write under `~/scynergy_results` with step-specific subdirectories such as `01_import/` and `02_qc/`
