# Data Organization

Each dataset is organized into a set of configuration files and data files that support dataset metadata, cell-level information, gene expression, gene scores, and chromatin accessibility visualization. 

**Note:** File names can be customized through the [config file](Configuration). The files listed here represent the default naming conventions.

## Dataset Configuration

Three RDS files are used to define dataset metadata and visualization settings:

- **`appconf.rds`**: Stores dataset-level information, including the dataset title, data type, abstract, and reference.
- **`sc1def.rds`**: Stores default configuration parameters for data visualization and plotting.
- **`sc1conf.rds`**: Stores metadata and display settings for cell-level annotations, including color assignments for different metadata factors.

## Cell Info

- **`sc1meta.rds`**: Stores the cell information matrix, including cell-level metadata and annotations.

## Gene Expression

Gene expression data are stored separately from the corresponding gene index:

- **`sc1gexpr.h5`**: Stores gene expression values in HDF5 format.
- **`sc1gene.rds`**: Stores the corresponding gene name index used to identify and retrieve expression data.

## Molecules

- **`molecules.h5`**: Stores molecule-level data in HDF5 format, organized as a named list with each element corresponding to a field of view (FOV).

## Gene Score and Chromatin Accessibility

This section describes the files required for gene score visualization and the exploration of chromatin accessibility.

- **Gene scores**
  - `sc1gscore.h5`: Stores gene score values in HDF5 format.
  - `sc1gsgene.rds`: Stores the corresponding gene name index.

- **ATAC coverage tracks**
  - `bws/`: Contains BigWig files storing ATAC-seq coverage signals.
  - BigWig files should be organized into subdirectories corresponding to the groups defined in `geneinfo`. The group names and directory structure must be consistent with the corresponding metadata.

- **Peak-to-gene links**
  - `sc1link.rds`: Stores peak-to-gene associations, when available. These links are used to identify genomic regions associated with target genes.

- **Peak coordinates**
  - `sc1peak.rds`: Stores the genomic coordinates of ATAC-seq peaks.

**Note:** Peak-to-gene links and ATAC coverage tracks are optional and are only required when the corresponding visualization features are enabled.


## Specific Submodule in Explorer: Peak Expression

Unlike gene scores, which store accessibility information aggregated at the gene level, this submodule requires chromatin accessibility values for individual peaks. Therefore, peak-level accessibility data must be provided in addition to the files used by the Gene Score and Chromatin Accessibility modules.

The required data files are:

- **Peak accessibility:** `sc1atac.h5` stores chromatin accessibility values for individual peaks in HDF5 format.
- **Peak coordinates:** `sc1peak.rds` stores the genomic coordinates of the peaks.
- **Peak-to-gene links:** `sc1link.rds` stores associations between peaks and their target genes.

The `sc1peak.rds` and `sc1link.rds` files follow the same format and requirements as those described in the **Gene Score and Chromatin Accessibility** section.

## Spatial Images

For spatial transcriptomics datasets, such as Xenium, MERFISH/MERSCOPE, Visium, and Stereo-seq, additional files can be provided to support spatial image visualization and cell segmentation overlays.

### 1. Cell Segmentation Boundaries

If cell segmentation data are available, they should be stored in `cell_border.rds`.

The file contains a named list, with each element corresponding to a field of view (FOV). The list names should match the FOV names used in the dataset.

Each list element is a data frame containing the following columns:

- **`x`**: X-coordinate of the boundary point.
- **`y`**: Y-coordinate of the boundary point.
- **`idx`**: Cell or polygon identifier, used to group boundary points belonging to the same cell.
- **`sampleID`**: Sample identifier associated with the cell.

### 2. Background Images

If microscopy images or other tissue images are available, they can be provided in `backgroundImage.rds` to serve as background layers for spatial visualization.

Supported image formats may include TIFF (`.tif` or `.tiff`), including single-channel or multichannel images, provided they can be converted into raster data. The image data should be preprocessed and stored in the RDS file rather than supplied as raw TIFF files.

The `backgroundImage.rds` file contains a named list, with each element corresponding to an FOV. Each element is itself a list containing three components:

- **`raster_df`**: A data frame representing the raster image, with the following columns:
  - `x`: X-coordinate.
  - `y`: Y-coordinate.
  - `value`: Pixel intensity or image value.

- **`FUN`**: An alignment function used to transform the image coordinates so that the background image aligns with the corresponding FOV.

- **`args`**: A list of additional arguments passed to the alignment function.

The alignment function typically handles image orientation and spatial registration. Depending on the source image and platform, its arguments may include:

- Image flipping (horizontal or vertical).
- Counterclockwise rotation.
- Image width and height.
- Clipping or cropping parameters.
- Other parameters required to align the image with the spatial coordinate system.

**Note:** The alignment parameters should be determined for each FOV to ensure that the background image matches the spatial coordinates of the corresponding cells or tissue regions.

## Cell Communications and Trajectory Analysis

This section describes the file formats used to store cell-level communication networks and trajectory inference results from external analysis tools.

### 1. Cell-Level Communications

Cell-level communication networks, such as those generated by SPRING, should be stored in `sc1edge.rds`.

The file contains a named list, with each element corresponding to a dimensionality reduction or embedding (e.g., `SPRING`).

Each list element is a link data frame containing two columns:

- **`source`**: Index of the source cell.
- **`target`**: Index of the target cell.

Both columns contain cell index numbers corresponding to the cell ordering in the dataset.

### 2. Trajectory Analysis

Trajectory inference results from tools such as Slingshot and Monocle 3 should be stored in separate files:

- **`slingshot.rds`**: Stores trajectory inference results generated by Slingshot.
- **`monocle3_pseudotime.rds`**: Stores pseudotime results generated by Monocle 3.

For Slingshot, the file contains a named list in which each element is a `PseudotimeOrdering` object. The list names correspond to the cell metadata factors used to define or identify the cell populations for trajectory analysis.

This organization allows multiple trajectory analyses, based on different cell annotations or grouping factors, to be stored within a single file.

## Interaction Heatmaps
All data required by this module should be stored in a subdirectory named `cools` within the dataset folder.

The `cools` directory contains three types of data:

- **Factor-specific subdirectories:** Each subdirectory contains `.mcool` files representing chromatin interaction profiles for a particular factor or experimental group. Each factor corresponds to a subdirectory within the `cools` directory, excluding the reserved `interactions` and `gene_annotations` directories.
- **`interactions/`:** Contains BEDPE files describing the detected chromatin interactions.
- **`gene_annotations/`:** Contains gene annotation files used to display gene models.

The BEDPE files in the `interactions/` directory must have the same filename prefix as their corresponding `.mcool` files. Importantly, interaction BEDPE files are shared across factor directories when the `.mcool` files have the same filename prefix.

For example, a project directory may have the following structure:

```
project_folder/
├── group1/
│   ├── profile1.mcool
│   └── profile2.mcool
├── group2/
│   ├── profile1.mcool
│   └── profile3.mcool
├── interactions/
│   ├── profile1.bedpe
│   ├── profile2.bedpe
│   └── profile3.bedpe
└── gene_annotations/
    └── geneAnnotationsExonUnions.bed
```

**File matching:** The module matches interaction files to `.mcool` files based on their filename prefixes. For example, loading either `group1/profile1.mcool` or `group2/profile1.mcool` will load the same `interactions/profile1.bedpe` file.

### Gene Annotations

The gene annotation file must be named:

`geneAnnotationsExonUnions.bed`

This file provides gene models for visualization in HiGlass. A symbolic link (soft link) to the annotation file is also supported.

To generate this file, follow the [HiGlass Clodius gene annotation documentation](https://github.com/higlass/clodius/blob/main/docs/genomic/gene-annotation.rst).
