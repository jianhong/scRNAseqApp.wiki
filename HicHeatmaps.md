I've reorganized the page to introduce the module and explain how users interact with the visualization first, followed by the data requirements. I've also clarified that interaction BEDPE files are shared across factors when filenames match.

# Interaction Heatmaps

## Overview

The **Interaction Heatmaps** tab allows users to visualize pseudobulk chromatin interaction signals detected using **scHiCAR, HiRES, STORM, or Dip-C**.

The module uses **HiGlass.js** as its frontend visualization framework to display chromatin interaction heatmaps together with gene annotations and detected interaction calls.

## Visualization and User Interaction

### Factor Selection

Users can select from the available factors or experimental groups. Each factor corresponds to a subdirectory within the `cools` directory, excluding the reserved `interactions` and `gene_annotations` directories.

### Heatmap Comparison

The module supports side-by-side comparison of two heatmaps, allowing users to explore differences in chromatin interaction patterns between selected factors or experimental groups.

### Visualization Layout

The visualization panel is organized as follows, from top to bottom:

1. **Genomic coordinates:** Displays the genomic coordinate scale.
2. **Interaction heatmap:** Displays pseudobulk chromatin interaction signals.
3. **Gene annotations:** Displays gene models across the selected genomic region.
4. **Combined horizontal heatmap and interactions:** Displays the horizontal interaction signal track together with the detected chromatin interactions.

### Genomic Region Navigation

Users can navigate to genomic regions using the search bar in two ways:

- **Coordinate search:** Enter genomic coordinates to jump directly to a specific genomic region.
- **Gene search:** Search by gene name to navigate to the corresponding genomic location.

## Data Organization

All data required by this module should be stored in a subdirectory named `cools` within the dataset folder.

The `cools` directory contains three types of data:

- **Factor-specific subdirectories:** Each subdirectory contains `.mcool` files representing chromatin interaction profiles for a particular factor or experimental group.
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

## Gene Annotations

The gene annotation file must be named:

`geneAnnotationsExonUnions.bed`

This file provides gene models for visualization in HiGlass. A symbolic link (soft link) to the annotation file is also supported.

To generate this file, follow the [HiGlass Clodius gene annotation documentation](https://github.com/higlass/clodius/blob/main/docs/genomic/gene-annotation.rst).
