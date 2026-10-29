# Co-expression

This tab is used to investigate **gene co-expression** and contains four submodules:

1. **Gene Expression vs. Gene Expression**: Side-by-side plots of the expression of two genes.
2. **Gene Co-expression**: Color-coded visualization of the expression of two genes in a single plot.
3. **3D Gene Co-expression**: A 3D visualization of the log2 fold changes of two genes in relation to a dimension reduction.
4. **Multiple Gene Pairs Co-expression**: Visualization of the **Reciprocal Expression Index (REI)** for multiple gene pairs.
5. **Sunburst Plot**: Visualization of the expression patterns of multiple genes.

For each submodule, the **Top Panel** is used to control cell selection and plot parameters. Please refer to the [Top Controller Panel](Topcontroller) for more details.

The **Plot Panel** is used to visualize the data, display statistical tables, and provide options for downloading plots and data.

## Gene Expression vs. Gene Expression

This submodule allows users to visualize the expression of two features side-by-side in low-dimensional or spatial representations.

After applying cell subset filters in the [Top Controller Panel](Topcontroller), users can compare the expression of two genes or gene scores.

The **Plot Controls**, **Plot Panel**, and **Download Panel** are the same as those described in [Gene Expression/Gene Score Plots](CellinfoGeneexpr).

## Gene Co-expression

This submodule allows users to visualize the co-expression of two genes in low-dimensional or spatial representations.

### Plot Methods

The plot controls provide several methods for visualizing gene co-expression.

#### Dotplot

The **Dotplot** uses the selected dimension reduction as the X- and Y-axis coordinates. The expression levels of the two selected genes are represented using color.

#### XY Scatter with Spearman Correlation

The **XY Scatter** plot uses the expression of **Gene 1** on the X-axis and **Gene 2** on the Y-axis. The plot also displays the **Spearman correlation** between the two genes.

For both the Dotplot and XY Scatter plots, the expression levels of the two genes are represented using a two-color gradient.

Each gene is assigned a color that ranges from **gray** (low expression) to its selected color (high expression). When both genes have high expression, their colors are combined to produce a mixed color.

The color is calculated using bilinear interpolation:

$$
f(x,y) =
\frac{
(L-x)(L-y)Q_{11}
+x(L-y)Q_{21}
+(L-x)yQ_{12}
+xyQ_{22}
}{L^2}
$$

where:

* $x$ and $y$ are the ranks of the expression levels of the two genes.
* $L$ is the maximum rank
* $Q_{11}$ is the color representing low expression of both genes (gray).
* $Q_{21}$ is the selected color for **Gene 1**.
* $Q_{12}$ is the selected color for **Gene 2**.
* $Q_{22}$ is the combined color of **Gene 1** and **Gene 2**.

#### Ridgeplot

The **Ridgeplot** displays the expression distributions of the two genes as stream plots.

The stream type can be selected from:

* **Mirror**
* **Ridge**
* **Proportional**

By default, cells are ranked along the X-axis according to their expression levels. When **Normalize by Total** is selected, the X-axis represents the percentage of cells rather than the cell rank.

### Cell Statistics

The cell statistics table summarizes the expression patterns of the two selected genes.

The table includes the **number of cells** and the **percentage of cells with expression > 0** for each category:

* **Both**: Both genes are expressed.
* **Gene 1**: Only Gene 1 is expressed.
* **Gene 2**: Only Gene 2 is expressed.
* **None**: Neither gene is expressed.

## 3D Gene Co-expression

This submodule visualizes the relationship between the expression of two genes and their corresponding low-dimensional representation in a 3D plot.

After applying cell subset filters in the [Top Controller Panel](Topcontroller), the plot displays:

* **X-axis**: Dimension 1
* **Y-axis**: Dimension 2
* **Z-axis**: Log2 fold change

The plot is powered by **Plotly.js** and supports interactive exploration. Users can:

* Zoom in and out.
* Pan across the plot.
* Rotate the 3D view.
* Export the current view as a PNG image.

## Multiple Gene Pairs Co-expression

This submodule visualizes the **Reciprocal Expression Index (REI)** for multiple gene pairs using bar plots.

### Reciprocal Expression Index (REI)

The **REI** is an adjusted index of reciprocal expression, calculated using the following formula:

$$
\mathrm{REI} = 2 \cdot \left(
\frac{\max(x) + K}{\sum(x) + 2K} - 0.5
\right)
$$

where:

* \(x\) represents the counts of cells expressing each gene (>0) in a pair.
* \(K\) is a pseudocount used to smooth the index when counts are low. A larger \(K\) pulls the REI closer to zero.

The **REI** reflects the balance of cell counts between the two genes. Values closer to zero indicate more balanced counts, whereas larger absolute values indicate a greater imbalance.

### Gene Pair Input

Enter gene pairs in the **Gene List** input area. Separate the two genes in each pair with a comma (`,`), and separate pairs using a semicolon (`;`) or a newline.

A maximum of **50 gene pairs** can be entered.

For example:

```text
geneA,geneB;
geneC,geneD;
geneE,geneF
```

### Plot Controls

* **Pseudocount** — Sets the \(K\) value used in the REI calculation. Increasing this value pulls the REI closer to zero, particularly for gene pairs with low cell counts.
* **Group By** — Groups cells according to the selected cell information and calculates the cell counts for each subgroup.
* **Plot Order** — By default, gene pairs are ordered in descending order of their maximum REI values. Users can customize the order by dragging and dropping the gene pairs in the reordering interface.


## Sunburst Plot

The **Sunburst Plot** submodule visualizes the expression patterns of multiple genes grouped by categorical cell information, such as **library** or **cluster**.

The expression level of each selected gene is rescaled to the range **0–1**. The plot displays a maximum of **5,000 events**.

### Co-expressed Cells

By default, **Co-expressed (all > 0)** is selected. This option includes only cells in which **all selected genes have expression greater than 0**.

When this option is unchecked, cells in which one or more selected genes have no expression can also be included.

### Plot Types

The available plot types include:

* **Sunburst**: Displays the relative expression pattern for each cell as a sunburst plot.
* **Pie**: Displays the expression pattern as a pie chart.
* **Donut**: Similar to a pie chart, but with a transparent center.
* **Bar**: Displays relative expression as a bar plot.
* [**Density**](https://youtu.be/aPX3__QWVzI): Displays the expression relationship between two genes. This plot type supports a maximum of two genes and is similar to a FACS plot.
* **Stream**: Displays expression patterns as a stream plot.
* **Sum**: Represents the combined expression of the selected genes using their sum.
* **Max**: Represents the expression using the maximum expression value among the selected genes.
* **Mean**: Represents the expression using the mean expression value of the selected genes.
