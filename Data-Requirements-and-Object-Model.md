# Data Requirements and Object Model

## Input data

CellSync starts from the `.h5` files produced by the Mission Bio Tapestri pipeline.

| Layer in the H5 | Required? | Used for |
|---|---|---|
| `assays/dna_variants` (AF, DP, GQ, NGT) | Required | Genotypes, QC, somatic and LOH calling, clones |
| `assays/dna_read_counts` | Optional | Copy-number profiles and arm-level CN |
| `assays/protein_read_counts` | Optional | Protein normalization and cell typing |
| `assays/vdj_read_counts` | Optional | Clonotypes, which seed tumor vs. reference cell classification |
| `all_barcodes/protein_read_counts` | Optional | Empty-droplet background for DSB normalization |

The genome build is read from the H5 metadata and stored in `metadata(sce)$genome_build`. Tapestri output is usually **hg19**, while CellSync's annotation and arm-boundary resources are **hg38**, so annotation and CNV arm calls refuse to run across builds. Lift over first with `standardize_sce_variants_to_hg38(sce, chain_path = "hg19ToHg38.over.chain")` (the UCSC chain file is not bundled).

A fully simulated example file ships with the package:

```r
h5 <- system.file("extdata", "TAP-0000.h5", package = "CellSync")
```

## The `SingleCellExperiment` object

`create_sce_from_h5()` returns one `SingleCellExperiment` per sample, with **variants as rows and cells as columns**.

**Main assays**

| Assay | Meaning |
|---|---|
| `VAF` | Variant allele frequency per cell (0-100 scale) |
| `DP` | Read depth |
| `GQ` | Genotype quality |
| `NGT` | Genotype call: 0 = ref, 1 = het, 2 = hom alt, 3 = missing |

**rowData** (one row per variant): `CHROM`, `POS`, `REF`, `ALT`, `variant_id`, `variant_QC`. Annotation steps add columns such as `gene_name`, `aa_short`, `region`, and `variant_type` (Somatic/Germline).

**colData** (one row per cell): starts with `Barcode` and `Sample`. QC adds per-cell metrics and flags (`cell_call_rate`, `cell_median_DP`, `low_quality`, ...), VDJ processing adds clonotype columns (`PrimaryClonotype`, ...), and cell classification adds `cell_classification` (`tumor`, `reference`, or `ambiguous`).

**altExps**

| altExp | Contents |
|---|---|
| `CNV` | Amplicon read counts (`read_counts`); after CNV calling also `copy_number`, `log2ratio`, and related assays |
| `CNV_arm` | Arm-level copy number per cell (added by `calculate_SC_CN_PaperMethod_Centered()`) |
| `Protein` | Raw counts (`Protein`); normalization adds `clr` or `dsb` |
| `VDJ` | Immunoglobulin V/D/J read counts (`counts`) |

**metadata** records how the object was built: the source file, import options (including any subsampling via `max_cells` / `downsample_frac`), the genome build, empty-droplet background used for DSB, and step-level outputs such as `variant_type_matrix`.

## Large files

For large H5 files, `create_sce_from_h5()` can subsample cells (`max_cells`, `downsample_frac`, both off by default and announced with a warning) or keep the large SNV layers on disk with `use_delayed_array = TRUE`.
