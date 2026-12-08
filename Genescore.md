# ATAC Track vs. Gene Expression / Score

This tab allows users to visualize **chromatin accessibility** and **gene expression or gene score** information side-by-side for scATAC-seq or scMultiome data.

The **Top Panel** is used to control cell selection and plot parameters. Please refer to the [Top Controller Panel](Topcontroller) for more details.

The **Plot Panel** is used to visualize the data, display statistical tables, and provide options for downloading plots and data.

## Gene Expression / Gene Score Plot

For information about the Gene Expression / Gene Score plot, please refer to the **Gene Expression/Gene Score Plots** section in [Cell Info vs. Gene Expression](CellinfoGeneexpr).

## ATAC Track Plot

The **ATAC Track Plot** displays chromatin accessibility tracks together with linked genomic annotations in a **IGV-style** format.

The genomic region is specified using the format:

```text
seqname:start-end
```

For example:

```text
chr1:10000-20000
```

The coordinate must be provided as a string in the `seqname:start-end` format, with `end >= start - 1`.

The genomic region shown in the ATAC Track Plot is linked to the feature selected in the **Gene Expression / Gene Score Plot**. When the selected gene is changed, the corresponding genomic coordinates in the ATAC Track Plot are updated accordingly.

There are four small buttons for quickly adjusting the genomic coordinates: **Zoom In (+)**, **Zoom Out (−)**, **Move Left (<)**, and **Move Right (>)**. Clicking any of these buttons automatically updates both the **Coordinates** field and the corresponding plot.

### Track Groups

The tracks can be grouped according to the selected cell information. The grouping is controlled by the **Cell information to subset** option in the **Top Panel**. Changing this selection updates the groups displayed in the ATAC tracks.

### Download Panel

Please refer to the [Download Panel](Downloadpannel) for information about downloading plots and data.

## Data Organization

All data required by this module should be stored within the dataset folder.

The data files are organized as follows:

- **Gene scores:** Gene score values are stored in `sc1gscore.h5`, while the corresponding gene name index is stored in `sc1gsgene.rds`.
- **Gene expression:** Gene expression values are stored in `sc1gexpr.h5`, while the corresponding gene name index is stored in `sc1gene.rds`.
- **ATAC coverage tracks:** BigWig files containing ATAC coverage signals should be stored in the `bws/` subdirectory. They should be further organized into subdirectories corresponding to the groups defined in `geneinfo`, maintaining consistent group names and directory structures.
- **Peak-to-gene links:** If associations between peaks and their target genes are available, they should be stored in `sc1link.rds`.
- **Peak coordinates:** Genomic coordinates of the peaks are stored in `sc1peak.rds`.
