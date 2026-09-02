# Installation

This page describes how to install **scRNAseqApp** and its dependencies.

## Requirements

Before installing scRNAseqApp, make sure that you have:

* A recent version of R (>=4.6.0)
* A working installation of the required R packages
* Sufficient memory for the single-cell datasets you plan to explore

For large datasets, memory requirements can be substantially higher than those of a typical R analysis.

## Install from Bioconductor

```r
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")

BiocManager::install("scRNAseqApp")
```

Then load the package:

```r
library(scRNAseqApp)
```

## Install the Development Version

To install the latest development version from GitHub:

```r
if (!requireNamespace("remotes", quietly = TRUE))
    install.packages("remotes")

remotes::install_github("jianhong/scRNAseqApp")
```

Replace `jianhong/scRNAseqApp` with the actual GitHub repository.

## Verify the Installation

After installation, check that the package loads correctly:

```r
library(scRNAseqApp)

packageVersion("scRNAseqApp")
```

You can also check the installed package information with:

```r
sessionInfo()
```

## Common Installation Problems

### Package dependencies cannot be installed

Try updating your R and Bioconductor installation and then reinstall the package dependencies.

```r
BiocManager::install()
```

### The package loads but a function is missing

Make sure that you are using the expected version of scRNAseqApp:

```r
packageVersion("scRNAseqApp")
```

If you installed an older version, update the package and restart R.

### R cannot find the package

Check whether the package is installed:

```r
"scRNAseqApp" %in% rownames(installed.packages())
```

If this returns `FALSE`, reinstall the package.

## Getting Help

If the installation problem persists, please provide:

* R version
* scRNAseqApp version
* Operating system
* Complete error message

These details are usually sufficient to diagnose installation problems.
