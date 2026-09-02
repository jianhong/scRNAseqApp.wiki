# Frequently Asked Questions

## What is scRNAseqApp?

scRNAseqApp is an R/Bioconductor application for interactive exploration and visualization of single-cell RNA-seq datasets.

## What type of data can I use?

scRNAseqApp is designed for single-cell RNA-seq, ATAC-seq, multiome, Xenium, VisiumHD, and single cell level 3D structure data and associated cell-level metadata.

The exact supported input formats depend on the version of scRNAseqApp and the analysis workflow.

## Do I need to know R to use scRNAseqApp?

Basic R knowledge is recommended, particularly for installing the package, loading datasets, and starting the application.

Once the application is running, many analyses can be performed through the interactive interface.

## How much memory do I need?

Memory requirements depend strongly on the size of the dataset.

Small single-cell datasets can generally be analyzed on a typical desktop computer. Large datasets containing hundreds of thousands or millions of cells may require substantially more memory.

## Why does the application take a long time to start?

Startup time depends on the number of the dataset, and the available computational resources.

Large datasets may require additional time to load and initialize.

## Why can't I find a gene?

First check whether the gene is present in the dataset and whether the gene identifier used by the application matches the identifier in your dataset.

For example, a dataset may use:

* Gene symbols
* Ensembl gene IDs
* Species-specific gene identifiers

Gene naming and annotation differences are a common cause of missing genes.

## Why does a plot appear empty?

An empty plot may result from:

* No cells satisfying the current filtering criteria
* A gene that is not present in the dataset
* Incorrect metadata selection
* Missing dimensionality-reduction coordinates
* An overly restrictive subset

Try resetting the filters and checking the selected dataset and metadata.

## Can I use scRNAseqApp with my own dataset?

Yes, provided that the dataset has the required structure and metadata expected by the application.

See the documentation for the supported data format and required fields.

## Can I run scRNAseqApp on a server?

Yes. scRNAseqApp can be deployed in a server environment, such as a Shiny Server or another compatible Shiny hosting environment.

Server deployment may be preferable for large datasets because users do not need to download the complete dataset to their local computers.

## Can multiple users access the same application?

Yes, depending on the deployment configuration.

For a Shiny deployment, each user can typically have an independent application session while sharing the underlying application and dataset resources.

## Where can I report a bug?

Please report reproducible bugs through the GitHub issue tracker.

When reporting a problem, include:

* scRNAseqApp version
* R version
* Operating system
* Relevant dataset information
* Complete error message
* A minimal example that reproduces the problem, if possible

## How do I request a new feature?

Feature requests can be submitted through the GitHub issue tracker.

Please describe:

1. What you would like the application to do
2. Why the feature would be useful
3. An example of the expected behavior

## Where can I find more documentation?

See the project's GitHub repository and package documentation for additional information, tutorials, examples, and API documentation.
