Welcome to the Single-cell-RNA-seq wiki!

You will find here a short description on the modules available to run a single-cell RNA seq analysis with Eoulsan. For a first use of Eoulsan, please refer to the [tutorials](https://github.com/GenomicParisCentre/eoulsan/wiki) available in the wiki of the [core Eoulsan GitHub](https://github.com/GenomicParisCentre/eoulsan).

Here is a concise view of all the single-cells dedicated modules :

| Level | Workflow | Step | Module |
| -------- | -------- | -------- | -------- |  
| Preprocessing | SmartSeq2 | Extracts a metadata table from the design file | [reducer](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/wiki/Module-:-Cell-Data-Extractor) |
| Preprocessing | SmartSeq2 | Extracts genes metadata from the annotation file | [featuresmetadataextractor](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/wiki/Module-:-Features-Metadata-Extractor) |
| Preprocessing | SmartSeq2 | Merges expression files from unique cells | [matrixcreator](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/wiki/Module-:-Matrix-Creator) |
| Preprocessing | 10xGenomics | Create a whitelist of "true" cell barcodes | [umiwhitelist](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/wiki/Module:-Umi-whitelist) | 
| Preprocessing | 10xGenomics | Extract cell barcodes / UMI | [umiextract](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/wiki/Module:-Umi-extract) |
| Preprocessing | 10xGenomics | Assign reads to genes | [featurecounts](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/wiki/Module:-feature-counts) |
| Preprocessing | 10xGenomics | Count unique reads per genes per cell | [umicount](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/wiki/Module:-Umi-count) |
| Analysis | SmartSeq2 | Quality filtering of cells (MAD) | [MAD-filtering](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/wiki/Module-:-MAD-filtering) |
| Analysis | SmartSeq2 | Quality filtering of cells (basic) | [scqualitychecking01](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/wiki/Module-:-quality-checking) |
| Analysis | SmartSeq2 | Quality filtering of cells (saturation) | [saturation-filtering](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/wiki/Module-:-saturation-filtering) |
| Analysis | SmartSeq2 | Quality filtering of cells (thresholds) | [threshold-filtering](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/wiki/Module-:-threshold-filtering) |
| Analysis | SmartSeq2 | Normalization | [scpoolednormalization](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/wiki/Module-:-Spikeless-Pooled-Normalization) |
| Analysis | SmartSeq2 | Normalization (TPM/CPM)| [tpm](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/wiki/Module-:-TPM-CPM) or [cpm](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/wiki/Module-:-TPM-CPM) |
| Analysis | SmartSeq2 | Cells clustering with Seurat | [clustering-seurat](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/wiki/Module-:-Cell-Data-Extractor) |
| Analysis | SmartSeq2 | Differential expression with SCDE | [scde](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/wiki/Module-:-DGE-with-SCDE) |
| Analysis | SmartSeq2 | Lineage reconstruction with Monocle | [lineage-monocle](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/wiki/Module-:-Lineage-with-Monocle) |


