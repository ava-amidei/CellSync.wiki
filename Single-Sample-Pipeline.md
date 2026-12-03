# Single-Sample Pipeline

`run_mm_pipeline()` runs the full analysis for one sample and writes every step's output under `out_dir`.

```r
library(CellSync)

res <- run_mm_pipeline(
  h5_dir     = "path/to/sample.h5",
  out_dir    = "results/sample_01",
  chain_path = "hg19ToHg38.over.chain",  # Tapestri H5 files are hg19
  run_clones = TRUE
)

sce <- res$sce   # the updated SingleCellExperiment
res$paths        # where each step wrote its files
```

## Steps

Each step can be switched off with its `run_*` flag and tuned with a matching `*_args` list.

| Step | Flag (default) | Function | Settings |
|---|---|---|---|
| Import | (always) | `create_sce_from_h5()` | via `...` |
| QC metrics and plots | `run_qc` (TRUE) | `qc_compute()`, `qc_plot()` | `qc_args`, `qc_plot_args` |
| Liftover to hg38 | when `chain_path`/`chain_url` given | `standardize_sce_variants_to_hg38()` | `genome_from`, `genome_to` |
| Variant annotation | `run_basic_annotation` (TRUE) | `annotate_variants_basic()` | `basic_annotation_args` |
| ANNOVAR annotation | `run_annovar` (FALSE) | `add_annovar_annotations()` | `annovar_args` |
| VDJ clonotypes | `run_vdj` (TRUE) | `add_vdj_to_coldata()` | `vdj_args` |
| Protein normalization | `run_protein` (TRUE) | `process_protein()` | `protein_args` |
| Tumor vs. reference cells | `run_cell_types` (TRUE) | `infer_cell_types()` | `cell_type_args` |
| Copy number | `run_cnv` (TRUE) | `add_gc_content_to_cnv()`, `calculate_SC_CN_PaperMethod_Centered()` | `gc_args`, `cnv_args` |
| Somatic and LOH calls | `run_somatic` (TRUE) | `classify_variants_and_collect()` | `somatic_args` |
| Clone inference | `run_clones` (FALSE) | `infer_clones()` | `clone_args` |
| Copy-number subclones | `run_cn_subclones` (TRUE, when clones run) | `add_cn_subclones()` | `cn_subclone_args` |

Example: keep QC but use CLR protein normalization and skip ANNOVAR.

```r
res <- run_mm_pipeline(
  h5_dir = "sample.h5", out_dir = "results/sample_01",
  chain_path = "hg19ToHg38.over.chain",
  protein_args = list(normalization_method = "clr")
)
```

## Running the steps yourself

The [package vignette](https://ava-amidei.github.io/CellSync/articles/) walks through the same steps one function at a time on the bundled example file, which is the easiest way to see what each step adds to the object. The order matters: cell classification must come before copy number (the reference cells are the CN baseline) and before somatic calling (which compares tumor with reference cells).

## Where outputs go

If `out_dir` is not given, results go to a temporary directory. Set a default for the session with `options(cellsync.results_dir = "results")`. See [Reproducibility and Outputs](Reproducibility-and-Outputs) for the folder layout.
