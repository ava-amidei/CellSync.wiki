# Reports and Shiny App

## Patient reports

CellSync includes report-generation utilities designed to reuse analysis outputs rather than rerun the pipeline.

Primary functions:

- `make_patient_report()`
- `render_patient_report()`

`render_patient_report()` renders a PDF report from an existing `SingleCellExperiment` plus previously computed outputs such as somatic plot tables, clone outputs, CNV figures, and UMAP coordinates. The report template is stored under `inst/report_templates/patient_report.Rmd`.

## Cohort reports

For batch summaries and rollups, use:

- `cohort_qc_report()`
- `cohort_cnv_report()`
- `cohort_clone_report()`
- `cohort_report_all()`

`cohort_report_all()` is a convenience wrapper for the main cohort reporting steps.

## Shiny application

The repository includes a modular Shiny application under `SHINY_APP/` with modules for:

- upload
- QC
- variant annotation
- VDJ and protein processing
- cell-type inference
- copy number
- somatic and LOH analysis
- clone identification
- co-mutation analysis
- export

## Running the Shiny app

From the package root:

```r
shiny::runApp("SHINY_APP")
```

The application is configured for large Mission Bio uploads and can load the package from source with `pkgload::load_all("..")` when run from the `SHINY_APP` directory.

## When to use reports versus the app

- Use report functions for fixed, publication-ready outputs
- Use the Shiny app for interactive inspection and exploratory review
