# Stats

This tab is used to investigate stats and the x/y are not related with dimention reduction. It contains four submodules:

1. **Violinplot/Boxplot**: Violin plot/Box plot for a given cell information or gene expression/ gene score
2. **Proportion plot**: Proportion / cell numbers across different cell information
3. **bubbleplot /heatmap**: Dot plot or heatmap for gene expression
4. **Waffle plot**: Waffle plot for gene expression

## Violinplot / Boxplot

This tab allows users to visualize **gene expression** or **continuous cell information**, such as the **number of UMIs** or a **module score**, across groups of cells, such as **libraries** or **clusters**.

The cell information can be further **split by an additional cell information variable**, allowing users to examine distributions within subgroups. Cells can also be **subsetted based on cell information** before plotting.

Users can customize the visualization using the following options:

* **Plot Type**: Select **[Violin Plot](https://youtu.be/AvtCD20MWdg)** or **Boxplot**.
* **Show Data Points**: Show or hide individual data points.
* **Add Noise**: Add random noise (jitter) to the data points to improve their visibility.
* **Reorder Groups**: Change the order of groups displayed in the plot.
* **Font**: Adjust the font settings for the plot.

## Proportion plot

In this tab, users can visualise the composition of single cells based on one discrete cell information across another discrete cell information. Usage examples include the library or cellcycle composition across clusters.

Cells can also be **subsetted based on cell information** before plotting.

Users can customize the visualization using the following options:

* **Plot value**: Proportion or cell numbers. 
* **Flip X/Y**: Swap the X- and Y-axes.
* **Reorder Groups**: Change the order of groups displayed in the plot.
* **Font**: Adjust the font settings for the plot.

## Bubbleplot / Heatmap

This tab allows users to visualize the expression patterns of multiple genes grouped by categorical cell information, such as **library** or **cluster**.

The normalized expression values are **averaged across cells within each group** and then **log-transformed** before visualization.

The cell information can be further **split by an additional cell information variable**, allowing users to examine expression patterns within subgroups. Cells can also be **subsetted based on cell information** before plotting.

### Plot Types

The available plot types include:

* **Bubbleplot (Dot Plot)**: Displays gene expression using dot size and color.
* **Heatmap**: Displays the expression levels of multiple genes across groups.
* **Violin Plot**: Displays the expression distribution of multiple genes using multiple violin layers, with one gene represented by one layer.

### Plot Controls

Users can customize the visualization using the following options:

* **Flip X/Y**: Swap the X- and Y-axes.
* **Cluster Rows / Columns**: Cluster genes and groups in the Bubbleplot or Heatmap.
* **Scale Expression**: Scale gene expression values before visualization.
* **Point Size**: Adjust the point size in the Bubbleplot.
* **Dendrogram Side**: Select the side on which the dendrogram is displayed.
* **Dendrogram Width**: Adjust the dendrogram width in millimeters.
* **Legend Position**: Place the legend on the **right** or **bottom**.
* **Color Key Range**: Set the minimum and maximum values of the color scale.
* **Reorder Groups**: Change the order of groups displayed in the plot.
* **Colors**: Customize the colors used for groups or expression levels.
* **Font**: Adjust the font settings for the plot.


## Waffle Plot

The **Waffle Plot** visualizes gene expression levels while simultaneously showing the relative number of cells in each category, such as a cluster or cell type.

Compared with conventional visualization methods, the **Waffle Plot** provides both cell abundance and expression distribution. **Heatmaps and violin plots** visualize expression patterns but do not directly convey the relative number of cells in each category. **Dot plots** can show the proportion of expressing cells and mean expression, but the expression distribution across cells is summarized rather than explicitly represented. In contrast, the Waffle Plot preserves the **relative cell number** while displaying the **expression distribution across cells ranked by expression level**, allowing users to simultaneously assess cell abundance and heterogeneity of gene expression.

The plot is organized as a **gene × category grid**:

* Each **row** represents one gene.
* Each **column** represents one category, such as a cluster or cell type.
* Each waffle cell represents a group of cells with a similar expression rank for that gene.

### Cell Binning and Expression Ranking

For each gene, the category containing the **largest number of cells** is used as the reference category.

The cells in the reference category are:

1. Ranked according to their expression level of the gene.
2. Divided into **100 equal-sized bins**.
3. Averaged within each bin to obtain the mean expression level.
4. Displayed as a **10 × 10 waffle plot**, with each waffle cell representing one expression bin.

The expression ranking follows a fixed direction:

* The **bottom-left** waffle cell represents the **1% of cells with the highest expression**.
* The **top-right** waffle cell represents the **1% of cells with the lowest expression**.
* The remaining cells follow the same ranking direction from high to low expression.

### Categories with Fewer Cells

Categories with fewer cells use the **same bin size as the reference category** rather than being rescaled to fill the entire 10 × 10 grid.

For example, if the largest category contains **1,000 cells**, each bin contains **10 cells**:

* A category with 1,000 cells occupies all **100 bins** of the 10 × 10 waffle plot.
* A category with 100 cells occupies **10 bins**, corresponding to the 100 cells divided into groups of 10.
* These 10 bins are displayed starting from the **bottom-left** and continue along the same expression-ranking direction.
* A category with 50 cells would occupy **5 bins**.

Therefore, the number of displayed waffle cells reflects the **relative number of cells in each category**, while their position represents the **expression rank** of those cells.

### Color Scale

The color of each waffle cell represents the **mean expression level** of the cells within that bin.

The color scale is calculated using the expression values of **all cells for the corresponding gene**, rather than being independently scaled for each category. This allows expression levels to be directly compared across categories.

Overall, the Waffle Plot provides two pieces of information simultaneously:

* **Waffle area**: relative number of cells in each category.
* **Color**: expression level of the gene across cells ranked by expression.
