# Installing the rascal R package

The R statistical programming environment is needed in order to run rascal. Please see the [CRAN site](https://cran.r-project.org) for details on how to install R.

The latest version of rascal has been tested with R version 4.0 and above.

## Option 1 - installing with devtools

The advantage of installing using the devtools package is that dependencies will also be installed.

```
install.packages("devtools")
library(devtools)
install_github("crukci-bioinformatics/rascal")
```

This will install the latest development version of rascal. To install a stable release instead, add the version tag as follows.

```
install_github("crukci-bioinformatics/rascal@0.7.0")
```

## Option 2 - installing from a release tarball

Install dependencies from within an R session.

```
install.packages("tidyverse")
install.packages("optparse")
install.packages("shiny")
install.packages("shinyjs")
install.packages("colourpicker")
install.packages("DT")
```

Download a release tarball from https://github.com/crukci-bioinformatics/rascal/releases and install by running the following at the command prompt (not within R).

```
R CMD INSTALL rascal_0.7.0.tgz
```

## Optional dependencies

The Shiny web application and the utility script `fit_absolute_copy_numbers.R` can load segmented relative copy number data processed by QDNAseq in the form of a serialized QDNAseqCopyNumbers R object saved as an RDS file. The Biobase and QDNAseq Bioconductor R packages will also need to be installed if working with copy number data in this format.

```
install.packages("BiocManager")
BiocManager::install("Biobase")
BiocManager::install("QDNAseq")
```
