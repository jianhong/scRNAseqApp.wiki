# Cell Info vs Molecules

This tab allows users to visualize **cell information and molecule information side-by-side** in low-dimensional or spatial representations.

Please refer to the [Top Controller Panel](Topcontroller) for more information about the available controls.

For basic information about the **Cell Information Plot**, please refer to the [Cell Info vs Gene Expression](CellinfoGeneexpr) section.

## Molecules Plot

The **[Molecules Plot](https://youtu.be/8hJjRvAcxwI)** provides the following controls:

* A **multiple-selection dropdown menu** for selecting molecules to display. The dropdown initially shows the top 20 available molecules.
* A **Field of View (FOV)** dropdown menu for selecting the FOV to display.
* **Plot controls** for adjusting the appearance of the molecules plot.

If the molecule of interest is not listed in the dropdown menu, enter the molecule name or the beginning of the name. The dropdown list will automatically update to show the top 20 available molecules matching the entered characters.

### Cell Segmentation

When **Show Cell Segmentation** is selected, cell segmentation information is overlaid on the plot. See [Show Cell Segmentation](CellSegOpt) for details.

The colors used for cell segmentation are determined by the **currently selected cell information**.

### Axis Linkage for Side-by-Side Plots

When the **Dimension Reduction** selected in the [Top Controller Panel](Topcontroller) is the same as the selected **FOV**, the X/Y axes of the side-by-side plots are linked.

For example, when users zoom into a region of one plot, the other plot will automatically update to display the corresponding region of the same FOV.

To disable the axis linkage, please refer to [Axis Linkage for Side-by-Side Plots](XYlim).

> **Note:** Cell subset selection does not apply to the **Molecules Plot**. Molecule information is displayed for the selected FOV regardless of the cell subset.
