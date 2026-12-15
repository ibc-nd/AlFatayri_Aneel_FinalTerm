# Cancer Gene Expression Analysis

This project explores gene expression profiles across five cancer types (BRCA, COAD, KIRC, LUAD, and PRAD) using the TCGA Pan-Cancer dataset. The analysis compares k-NN classification using unfiltered and variance-filtered gene expression features to investigate how feature selection influences classification accuracy.

## Repository Structure

- 'analysis.Rmd' and 'analysis.html' contain the main R Markdown analysis and the knitted, self-contained HTML report.
- data/ contains labels.csv and the locally stored data.csv, which is excluded from GitHub using .gitignore due to its large file size.
- figures/ contains the generated PDF plots, including the gene expression scatter plot, PCA plot, box plot, and combined k-NN classification PCA plots.
- results/ contains the exported CSV tables for sample counts, expression categories, k-NN model performance, and confusion matrices, as well as sessionInfo.txt.

## Instructions

1. Download the supplied data.csv file from the course Canvas page and place it inside the data/ folder. This file is approximately 206 MB and is not included in the GitHub repository.
2. Open the project in RStudio. Ensure that ggplot2, dplyr, class, caret, patchwork, rmarkdown, and knitr are installed. Pandoc is also required and is included with RStudio.
3. Open analysis.Rmd and select Knit to HTML to generate the self-contained analysis.html report and regenerate the required tables and figures.
4. Reproducibility is maintained through relative file paths, training-set-based feature selection and scaling, and the use of set.seed(42). R and package versions are recorded in results/sessionInfo.txt.

## Acknowledgments

The dataset and assignment instructions were provided through the Introduction to Biocomputing course. ChatGPT was used to assist in troubleshooting R code.
