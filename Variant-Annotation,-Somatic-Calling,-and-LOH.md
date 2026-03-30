# Variant Annotation, Somatic Calling, and LOH

## Variant annotation

SCynergy supports two main annotation layers:

- `annotate_variants_basic()`: in-R annotation of gene, region, and protein-change fields
- `add_annovar_annotations()`: optional ANNOVAR-based enrichment when external resources are available

The package also provides helpers such as `write_annovar_input()`, `annovar_command()`, `parse_variant_id()`, and `standardize_sce_variants_to_hg38()`.

## Somatic and LOH classification

`classify_variants_and_collect()` is the primary function for somatic and LOH labeling. It updates the `SingleCellExperiment` and returns a plotting table for downstream summaries.

Expected outputs include:

- `rowData(sce)$variant_type`
- `metadata(sce)$variant_type_matrix`
- a plot-ready data frame in the return value

## Default filtering behavior

The package vignette documents several default behaviors:

- protein-coding variants are favored by default
- synonymous variants are excluded by default
- amplified-region artifact filtering can demote likely false-positive somatic calls

This is useful when distinguishing biologically plausible somatic events from panel artifacts or reference-like behavior.

## Downstream visualization

`make_variant_enrichment_plot()` provides a practical way to visualize tumor and reference proportions and to highlight somatic or LOH events that survived filtering.

## Typical pattern

```r
sce <- annotate_variants_basic(sce)

som_res <- classify_variants_and_collect(
  sce,
  sample_col = "Sample"
)

plot_res <- make_variant_enrichment_plot(som_res$plot.df)
```
