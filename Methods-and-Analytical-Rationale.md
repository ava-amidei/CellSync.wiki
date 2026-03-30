# Methods and Analytical Rationale

## Analytical design

SCynergy is structured around a simple principle: keep variant-level, cell-level, and modality-specific information synchronized inside one `SingleCellExperiment`, then add biologically meaningful annotations step by step.

## Why the workflow order matters

The package is organized so that each step provides context for the next:

1. Import establishes the raw assays and metadata.
2. QC identifies cells and variants that may distort interpretation.
3. Annotation adds gene- and protein-level meaning to raw variant coordinates.
4. Protein and VDJ processing improve immune and lineage interpretation.
5. Cell-type inference helps define tumor and reference populations.
6. CNV analysis provides structural context.
7. Somatic and LOH classification adds event-level interpretation.
8. Clone inference builds higher-level evolutionary structure.

## Tumor or reference framing

Several downstream analyses rely on tumor versus reference separation. In practice, this makes cell typing and cell classification central rather than optional, especially for CNV normalization and somatic interpretation.

## Why outputs are written to disk

SCynergy writes step-specific outputs so that:

- heavy analyses do not need to be rerun for every report
- cohort workflows can resume from intermediate products
- figures and tables can be inspected independently of the full object

## Recommended publication workflow

For manuscript-ready analysis:

1. save the imported and QC-processed `SingleCellExperiment`
2. save all plot and table outputs under a stable `out_dir`
3. keep a record of package version and arguments
4. render reports only from finalized outputs
5. archive exact input files and generated `.rds` objects
