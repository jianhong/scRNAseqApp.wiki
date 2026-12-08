# Gene Score vs. Gene Expression

This tab allows users to visualize **gene score** and **gene expression** information side-by-side or in a single figure for multiome data.

This tab contains three submodules:

1. **ATAC Track vs. Gene Expression** — Side-by-side plots of the ATAC track and gene expression.
2. **Gene Score vs. Gene Expression** — Side-by-side plots of gene score and gene expression.
3. **Gene Score vs. Gene Expression (2D)** — Visualization of gene score and gene expression in a single figure.

## ATAC Track vs. Gene Expression

Please refer to [ATAC Track vs. Gene Expression](Genescore).

## Gene Score vs. Gene Expression

This submodule provides side-by-side plots of **gene score** and **gene expression**. It is similar to the **Gene Expression vs. Gene Expression** submodule in [Co-expression](Coexpression), except that it displays gene score and gene expression rather than the expression of two genes.

By default, the same gene is selected for both plots. However, users can select two different genes for the side-by-side plots, allowing them to examine the relationship between the **gene score of one gene** and the **expression of another gene**, and to investigate whether open chromatin associated with one gene may be related to the expression of another gene.

## Gene Score vs. Gene Expression (2D)

This submodule is similar to the **Gene Co-expression** plot for two different genes. In the gene co-expression plot, the colors represent the expression levels of two different genes. In contrast, the **Gene Score vs. Gene Expression (2D)** plot represents the **gene score** and **gene expression** of the same gene.

Gene score reflects chromatin accessibility associated with regulatory regions of a gene, particularly its promoter region. This plot can therefore be used to investigate the relationship between chromatin accessibility and gene expression, and to assess whether increased chromatin accessibility is associated with increased gene expression.

For more details about the plot controls and visualization methods, please refer to the **Gene Co-expression** section in [Co-expression](Coexpression).

## Data Organization

All data required by this module should be stored within the dataset folder.

The data files are organized as follows:

- **Gene scores:** Gene score values are stored in `sc1gscore.h5`, while the corresponding gene name index is stored in `sc1gsgene.rds`.
- **ATAC coverage tracks:** BigWig files containing ATAC coverage signals should be stored in the `bws/` subdirectory. They should be further organized into subdirectories corresponding to the groups defined in `geneinfo`, maintaining consistent group names and directory structures.
- **Peak-to-gene links:** If associations between peaks and their target genes are available, they should be stored in `sc1link.rds`.
- **Peak coordinates:** Genomic coordinates of the peaks are stored in `sc1peak.rds`.
