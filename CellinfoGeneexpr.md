# Cell Info vs Gene Expression

This tab contains four submodules:

1. **Cell Information vs. Gene Expression**: Side-by-side plots of cell information and gene expression.
2. **Cell Information vs. Cell Information**: Side-by-side plots of two cell information variables.
3. **Gene Expression/Gene Score Comparison**: Side-by-side plots of gene expression or gene scores for two subsets of cells.
4. **Cell Deconvolution**: Visualization of cell-type deconvolution results.

For each submodule, the **Top Panel** is used to control cell selection and plot parameters. Please refer to the [Top Controller Panel](Topcontroller) for more details.

The **Plot Panel** is used to visualize the data, display statistical tables, and provide options for downloading plots and data.

The first three submodules are based on side-by-side combinations of **cell information**, **gene expression**, and/or **gene score** plots.

## Cell Information Plots

The **Cell Information Plot** displays cell-level metadata in reduced-dimensional or spatial coordinates.

At the top of the plot, users can select the cell information to display from a dropdown menu and adjust the plot controls.

### Plot Controls

The available plot controls are described in [Cell Information Plot Controls](CellinfoPlotControls).

### Cell Information Plot

The plot region displays the selected cell information in reduced-dimensional or spatial coordinates, when available. See [point plot region](PointPlot) for more details.

When logged in, users can modify the current cell information, including changing labels and colors and merging clusters. For details, please refer to the [Cell Information Editing Tutorial](https://youtu.be/i2lhE5Yn3Us?is=gpKc5ginjubcQsQp).

### Download Panel

Please refer to [Download Panel](Downloadpannel).

### Cell Number Statistics

When the other side of the plot displays gene expression or gene scores, a **cell number statistics** table is available. The table shows:

* The number of cells in each category of the selected cell information.
* The number of cells in which each selected gene is expressed.
* The percentage of cells expressing each selected gene.

## Gene Expression/Gene Score Plots

The **Gene Expression/Gene Score Plot** displays gene expression or gene scores in reduced-dimensional or spatial coordinates, when available.

At the top of the plot, users can select genes from a dropdown menu. The dropdown initially displays the top 20 available genes.

If the gene of interest is not listed, users can enter the gene name or the beginning of the gene name. The dropdown list will automatically update to display the top 20 available genes matching the entered characters.

### Plot Controls

The available plot controls are described in [Gene Expression/Gene Score Plot Controls](GeneexprPlotControls).

### Gene Expression/Gene Score Plot

The plot region displays gene expression or gene scores in reduced-dimensional or spatial coordinates, when available. See [point plot region](PointPlot) for more details.

### Download Panel

Please refer to [Download Panel](Downloadpannel).

## Subset Gene Expression/Gene Score Plots

After applying the cell subset filters in the [Top Controller Panel](Topcontroller), the **Subset Gene Expression/Gene Score Plots** submodule can be used to compare gene expression or gene scores between two subsets of cells.

The target gene is selected in the **Top Controller Panel**. Users can further subset the cells based on cell information. The cell information used for comparison can be selected in the Top Controller Panel, and a group of checkboxes allows users to select the categories to include in the comparison.

The **Plot Controls**, **Plot Panel**, and **Download Panel** are the same as those described in [Gene Expression/Gene Score Plots](GeneexprPlotControls).

## Cell Deconvolution Plots

The **[Cell Deconvolution Plot](https://youtu.be/JaMJ3oSPuSM)** is used to visualize cell-type deconvolution results, when available.

The application displays a maximum of **5,000 cells**. If more than 5,000 cells are available, a different subset of cells may be displayed each time the plot is generated.

The application expects cell deconvolution results to be stored as cell-level information, with the **proportion of each cell type** represented for each cell.

Users must select **at least two cell types** to generate the plots.

The available plot types are controlled through the **Toggle Plot Controls** button and include:

* **Sunburst**
* **Pie**
* **Donut**
* **Bar**
* **Density**
* **Stream**
