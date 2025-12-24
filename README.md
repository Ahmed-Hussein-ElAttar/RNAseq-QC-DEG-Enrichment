# RNAseq-QC-DEG-Enrichment
Quality control, RNA-seq differential expression,  and functional enrichment analysis focused on ET-1 signaling and decidualization.

# RNA-seq QC, Differential Expression and Enrichment Analysis

**Author:** Ahmed Hussein
## Analysis Summary

![RNA-seq analysis summary](analysis_summary.png)

This figure summarizes the quality control, differential expression analysis
using DESeq2 and limma, and functional enrichment results.

## Project Description
This project analyzes RNA-seq data to investigate gene expression changes related to
ET-1 signaling and decidualization.

Quality control and normalization assessment were performed on the provided
normalized expression data. The exact normalization method applied to the dataset
prior to analysis was not specified.

## Analysis Workflow
- Quality control and assessment of normalized RNA-seq data using PCA and RLE
- Differential expression analysis performed using both **DESeq2** and **limma**
  as complementary approaches to increase robustness and result validation
- Identification of differentially expressed genes (DEGs)
- Functional enrichment analysis using **GO Biological Process** via **clusterProfiler**

## Notes on Normalization
The analysis was conducted on pre-normalized RNA-seq data. While the specific
normalization method was unknown, additional quality control steps were applied
to ensure data consistency and suitability for downstream differential expression
and enrichment analyses.

## Platform
All analyses were performed using Google Colab.
