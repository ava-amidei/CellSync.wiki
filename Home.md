# CellSync Wiki

CellSync is an R package for end-to-end single-cell genomics analysis of Mission Bio data. The package centers on `SingleCellExperiment` objects and supports import, quality control, variant annotation, protein and VDJ processing, copy-number analysis, somatic and LOH calling, clone inference, cohort workflows, and report generation.

This wiki is organized as a practical reference for users who want to install the package, understand the data model, run analysis workflows, and interpret the outputs.

## What CellSync provides

- Import of Mission Bio `.h5` files into `SingleCellExperiment`
- QC metrics and diagnostic plots
- Basic in-R variant annotation and optional ANNOVAR integration
- Protein normalization and VDJ-aware metadata augmentation
- Cell-type inference and visualization helpers
- Copy-number processing and segmented CNV plotting
- Somatic and LOH classification
- Clone inference for single samples and cohorts
- Patient and cohort reporting utilities
- A Shiny application for interactive workflow exploration

## Recommended reading order

1. [Installation and Setup](Installation-and-Setup)
2. [Data Requirements and Object Model](Data-Requirements-and-Object-Model)
3. [Quick Start](Quick-Start)
4. [Single-Sample Pipeline](Single-Sample-Pipeline)
5. [Cohort Workflows](Cohort-Workflows)
6. [Reports and Shiny App](Reports-and-Shiny-App)

## Key entry points

- `run_mm_pipeline()`: main end-to-end single-sample workflow
- `create_sce_from_h5()`: import Mission Bio H5 into `SingleCellExperiment`
- `classify_variants_and_collect()`: somatic and LOH classification
- `calculate_SC_CN_PaperMethod_Centered()`: copy-number estimation
- `infer_clones()`: clone inference
- `cohort_import_h5()`: cohort import
- `cohort_report_all()`: cohort report wrapper
- `render_patient_report()`: render PDF reports from existing outputs

## Package scope

CellSync is designed for analysis workflows that start with Mission Bio H5 files and proceed through biologically interpretable outputs such as somatic variant tables, CNV summaries, clone assignments, enrichment plots, and report-ready figures.

## Version

This wiki describes CellSync version `0.99.0`. Full function documentation and the vignette are on the [package website](https://ava-amidei.github.io/CellSync/).
