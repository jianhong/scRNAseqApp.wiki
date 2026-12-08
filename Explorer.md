# Explorer

This tab allows users to visualize **gene expression** and **cell information** by adding new submodule plots. It provides greater flexibility for visualizing multiple plots—up to **8 plots**—on the same page.

The **Top Panel** is similar to the [Top Controller Panel](Topcontroller) used in other modules. It controls the **dimension reduction**, **cell subset selection**, and **graphic controls**.

The main difference is that the Explorer allows users to select **two different dimension reductions** and **two different cell subsets**. For each submodule plot, users can select either the **Group A** or **Group B** dimension reduction and either the **Group A** or **Group B** cell subset.

## Adding a New Submodule Plot

To add a new submodule plot:

1. Select the **module type** from the dropdown list.
2. Select the **module width**: **full width** or **half width** of the current page.
3. Select whether the plot should be **interactive**.
4. Click **+ NEW MODULE** to add the plot.

Each submodule reuses the corresponding plot module available in other tabs. For details about the individual plot types, please refer to:

* [Cell Info vs. Gene Expression](CellinfoGeneexpr)
* [ATAC Track vs. Gene Score](Genescore)
* [Co-expression](Coexpression)
* [Stats](Statsplot)

### Specific Submodule: Peak Expression

The **Peak Expression** submodule allows users to explore peak accessibility across dimensionality reduction embeddings, such as UMAP, when peak-to-gene associations are available.

Users can select a target gene from the **Linked Gene** dropdown menu. The module automatically populates the coordinate dropdown with all peaks linked to the selected gene. Selecting a genomic region displays its peak accessibility values across the selected dimensionality reduction embedding.

#### Data Organization

All data required by this submodule should be stored within the dataset folder.

The data files are organized as follows:

- **Peak accessibility:** Peak accessibility values are stored in `sc1atac.h5`.
- **Peak coordinates:** Genomic coordinates of the peaks are stored in `sc1peak.rds`.
- **Peak-to-gene links:** Associations between peaks and their target genes are stored in `sc1link.rds`.

## Submodule Controls

Each submodule plot provides four buttons for adjusting the layout:

* **Remove (X)** — Remove the submodule from the page.
* **Move Down (↓)** — Move the submodule below the next plot.
* **Move Up (↑)** — Move the submodule above the previous plot.
* **Resize Plot (⛶)** — Toggle the submodule width between **full width** and **half width** of the page.

## Lasso Selection

The Explorer is particularly useful for **lasso selection**. If an **interactive Cell Info** submodule plot is added to the Plot Panel, users can use the lasso tool on that plot to define a selection region. The lasso selection can then be applied to all submodule plots in the Explorer.

The **Apply Lasso Selection** and **Remove Lasso Selection** buttons in the Top Panel are used to apply or remove the lasso selection across all plots.

The [lasso selection](https://youtu.be/twTbALi4lZg) workflow is:

1. Add a new **interactive Cell Info** module.
2. Use the lasso tool in the submodule plot to select a region.
3. Click **Set Lasso Selection** in the submodule.
4. Adjust the lasso selection using the **New**, **Add**, or **Del** lasso types. Select the desired region and click **Set Lasso Selection**. The updated selection will not be reflected in the other plots until **Apply Lasso Selection** is clicked in the Top Panel.
5. Click **Apply Lasso Selection** in the Top Panel to apply the lasso selection to all plots.
6. Optionally, download the **CSV** file containing the cell IDs from the applied lasso selection. These cell IDs can be used for downstream analysis.
