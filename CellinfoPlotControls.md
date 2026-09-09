# Cell Information Plot Controls

The **Cell Information Plot Controls** provide options for filtering cells and controlling the appearance of the cell information plot.

## Subset Current Selected Cells by Percentage

This option allows users to [display a percentage of the currently selected cells](https://youtu.be/f2Q_QSaiRCw).

* **100%**: Display all cells.
* **50%**: Display 50% of the cells.
* **30%**: Display 30% of the cells.

The cells are sampled separately within each category of the currently selected cell information. For example, if **Cluster** is selected and there are three clusters, setting the percentage to **30%** displays approximately 30% of the cells from each cluster.

## Color Set

For continuous cell information, users can select the color scale used in the plot.

For categorical cell information, the application uses the predefined colors for the corresponding categories.

## Plot Order

Controls the order in which cells are drawn in the plot.

## Show Cell Information Labels

[Controls whether cell information labels](https://youtu.be/BhB5wa81YWY) are displayed in the plot.

## Cell Information Labels to Show

Allows users to select which cell information labels are displayed.

By default, the labels correspond to the cell information selected for the plot. If different labels are available for the same cell information, users can select an alternative label here.

## Hide Filtered Cells

By default, filtered cells are displayed as gray points in the background.

When **[Hide Filtered Cells](https://youtu.be/Em_77Kl-8yM)** is selected, filtered cells are removed from the plot completely.

## Show Lineages

Displays lineage information when lineage data, such as **Slingshot** results, is available.

## Show Cell-Cell Links

Displays cell-cell links when link information, such as **SPRING** results for scRNA-seq data, is available.

Cell-cell link information should be stored as a list of data frames containing `source` and `target` columns. The list names should correspond to the reduction names.

For example, for SPRING cell-cell links:

* Save the SPRING coordinates using the reduction key `SPRING`.
* Store the corresponding `source` and `target` information in a data frame.
* Store this data frame as an element of a list named `SPRING`.

## Show Cell Segmentation

See [Show Cell Segmentation](CellSegOpt) for details.

## Show Spatial Image

See [Show Spatial Image](SpatialImg) for details.


## Manually Set X/Y Axis

See [Manually Set X/Y Axis](XYlim) for details.

## Create New Cell Information

When logged in, users can create new cell information based on the currently selected cell information.

For more details, please refer to the [Cell Information Editing Tutorial](https://youtu.be/i2lhE5Yn3Us?is=gpKc5ginjubcQsQp).
