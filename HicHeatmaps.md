I've reorganized the page to introduce the module and explain how users interact with the visualization first, followed by the data requirements. I've also clarified that interaction BEDPE files are shared across factors when filenames match.

# Interaction Heatmaps

## Overview

The **Interaction Heatmaps** tab allows users to visualize pseudobulk chromatin interaction signals detected using **scHiCAR, HiRES, STORM, or Dip-C**.

The module uses **HiGlass.js** as its frontend visualization framework to display chromatin interaction heatmaps together with gene annotations and detected interaction calls.

## Visualization and User Interaction

### Factor Selection

Users can select from the available factors or experimental groups.

### Heatmap Comparison

This module supports side-by-side comparison of two or more heatmaps, allowing users to explore differences in chromatin interaction patterns across selected factors or experimental groups.

Two heatmap viewers are provided:

- **Viewer 1 (Main Cooler Viewer):** The primary viewer for comparing heatmaps. By default, it displays two heatmaps side by side with synchronized genomic positions and zoom levels.
- **Viewer 2 (Mini Viewer):** Located in the upper-right corner, this viewer allows users to create a mini-preview of the regions or datasets of interest. Once the desired views are configured, click **"Copy the views 2 to views 1"** to transfer the view configurations to the main Cooler Viewer.

To compare more than two heatmaps, use the **"Cooler viewer 1"** selection input to select multiple available Cooler files. The selected heatmaps will be displayed side by side in the main viewer.

**Note:** Avoid selecting too many Cooler files simultaneously, as loading multiple heatmaps can create network bottlenecks and affect application performance.

Powered by **HiGlass.js**, the module also allows users to customize viewer configurations to access additional features and functionalities.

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
