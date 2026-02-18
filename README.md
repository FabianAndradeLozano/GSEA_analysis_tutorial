# GSEA Analysis

To perform Gene Set Enrichment Analysis (GSEA), download the latest version of the software from https://www.gsea-msigdb.org/gsea/downloads.jsp for your operating system, and verify your system meets the Java version requirements.

For a complete guide to the GSEA page, file formats, and software usage, see the tutorial:

https://www.youtube.com/watch?v=KY6SS4vRchY&t=2124s

Also, for detailed information, see the GSEA User Guide:
https://docs.gsea-msigdb.org/#GSEA/GSEA_User_Guide/

# Files Required

The GSEA software requires two main input files: 

1. normalized gene read counts in TXT format
    
    From the **normalized read counts**, we prepared the appropriate files to run the GSEA analysis, adding the Gene name and Description column (ensembl gene id).
    
    ![image.png](GSEA%20analysis/image.png)
    
2.  sample condition descriptions in CLS format
    
    The **CLS file** defines the conditions for each sample column to compare. It specifies the number of samples, levels, level names, and the level name for each sample (matching the column names in the normalized file).
    
    Check that the order of the sample column names in the normalized read counts matches the condition set in the 3rd line of the CLS file; otherwise, the comparison will be incorrect.
    
    ![image.png](GSEA%20analysis/image%201.png)
    

## GSEA Loading data and run configuration

**GSEA Load data** 

On the main menu, click on "Load data", and then click on the section "Method 1" → Browse for files…, search for the normalized_counts and CLS files in your folder browser and upload them. 

If the upload completes with no errors, continue with the section Run GSEA. If not, check your file formats, number of samples, levels, spaces, etc.

**Run GSEA**

For the sake of this tutorial, we will perform a basic analysis using the mouse MH: hallmark gene sets, which contain "Hallmark gene sets that summarize and represent specific well-defined biological states or processes and display coherent expression."

This collection of gene sets gives an overall overview of the most representative biological processes. However, if you are interested in gene sets related to the immune system, it may be more useful to use the M7: immunologic signature gene sets. For more information about specific gene set descriptions and collections, see:

**GSEA disclaimer:** NOTE: we strongly discourage running analyses against the full Mouse MSigDB GMTs. We recommend using the above GMTs instead for more focused results.
https://www.gsea-msigdb.org/gsea/msigdb/index.jsp

The following inputs were set for the **Required fields** section:

- **Expression dataset:** Normalized_counts.txt (see Files 1 section).
- **Gene sets database:** mh.all.v2026.1.Mm.symbols.gmt in the Mouse collections tab.
- **Number of permutations:** 1000
- **Phenotype labels:** choose the comparison you want to study.
- **Collapse/Remap to gene symbols:** "No-collapse", as we are using RNA-seq data and already have gene symbol columns.
- **Permutation type:** "gene_set", because the number of samples for each condition is below seven (this determines how p-values are calculated by randomizing either phenotype labels or genes in the gene set).
- **Chip platform:** "Mouse_Gene_Symbol_Remapping_MSigDB.v2026.Mm.chip", as our Name column in normalized_counts.txt corresponds to the Gene_symbol nomenclature.

For **Basic fields**:

- **Analysis name:** (enter a descriptive name for your analysis)
- **Enrichment statistic:** Weighted (default, recommended)
- **Metric for ranking genes:** "Signal to noise" (default). If the number of control samples is below 3, set "Ratio of classes".
- **Gene list sorting mode:** "real" values
- **Gene list ordering mode:** "descending" - this determines how GSEA ranks the list (descending: top genes are most positively associated; ascending: top genes are most negatively associated).
- **Max size:** exclude larger sets: 300 (larger sets are often non-specific and can dominate results)
- **Min size:** exclude smaller sets: 15 (smaller sets are statistically unstable and can produce false positives)
- **Save results in this folder:** path to save your results.

![image.png](GSEA%20analysis/image%202.png)

For more details about fields and the advanced section, see:
https://docs.gsea-msigdb.org/#GSEA/GSEA_User_Guide/#run-gsea-page

After configuration in Run GSEA, you can run your analysis. 

![image.png](GSEA%20analysis/082a2d7b-4a6f-4800-9b35-2c4130857447.png)

# GSEA Reports

For each run, your report links will be saved in the section:

![image.png](GSEA%20analysis/image%203.png)

Click on the status link for the analysis you are interested in, and the results will open in your browser. 
For interpretation of your results, see this quick guide:
[https://www.metwarebio.com/gsea-enrichment-analysis-guide/](https://www.metwarebio.com/gsea-enrichment-analysis-guide/)
and the official GSEA guide for interpreting results for more information:
https://docs.gsea-msigdb.org/#GSEA/GSEA_User_Guide/#interpreting-gsea-results

## Overview

On the main page, you will find a summary and links to the results for the enriched gene sets found for both the control and treatment groups. 

![image.png](GSEA%20analysis/image%204.png)

## Enrichment results in HTML

If you click on the results for phenotype B, you will find a table with the total number of gene sets enriched for group B, along with different enrichment metric scores and p-values: 

![image.png](GSEA%20analysis/image%205.png)

- **SIZE**
    - The total number of genes in this gene set.
- **ES (Enrichment Score)**
    - A running sum statistic that **measures the degree to which a gene set is overrepresented** at the top (upregulated) or bottom (downregulated) of the ranked gene list.
    - A positive **ES** suggests **upregulation**, and a negative ES suggests **downregulation** in the phenotype.
- **NES (Normalized Enrichment Score)**
    - The ES normalized to account for the number of genes in the gene set.
    - It allows comparison across gene sets.
    - **Higher absolute values indicate stronger enrichment (higher relative number of genes found in a set).**
- **NOM p-val (Nominal p-value)**
    - Measures the statistical significance of the enrichment score.
    - **A lower p-value (<0.05)** indicates the gene set is significantly enriched.
- **FDR q-val (False Discovery Rate)**
    - Adjusted p-value to correct for multiple testing (similar to the Benjamini-Hochberg correction).
    - **Values < 0.25** are typically considered significant.

### Key metric parameters to filter the results 💡

- **Highly enriched gene sets** have **high NES** and **low FDR q-values** (p-value < 0.05, q-value < 0.25).

## Gene Set (GS) Details

If you want more information about a specific gene set, click on "details…" and a new window will open:
In this plot, the y-axis represents the enrichment score, and the x-axis shows the ranked gene list position. The green line goes up when a gene from the set is found, and goes down when it is not. Each black tick represents a gene from the HALLMARK_OXIDATIVE_PHOSPHORYLATION gene set.

The **high concentration of black ticks on the left** indicates that these genes are among the most **significantly upregulated** in the ranked gene list.

If the black ticks cluster:

- On the left → pathway genes are mostly upregulated
- On the right → mostly downregulated
- Randomly spread → not enriched

The blue and red colors at the bottom of the black ticks indicate genes upregulated in the experimental group B (red) versus the control group D (blue). 

![image.png](GSEA%20analysis/image%206.png)

## Gene Table

This table lists the genes found in the gene set, in the same order as they appear in the enrichment plot above. 

![image.png](GSEA%20analysis/image%207.png)

- **RANK METRIC SCORE**
    - A score that measures how **strongly** a gene is correlated with the phenotype.
    - **Higher scores** indicate a stronger correlation.
- **RUNNING ES (Enrichment Score Contribution)**
    - The contribution of the gene to the overall **Enrichment Score (ES)** as the ranking progresses.
    - A higher running ES means the gene contributes significantly to the enrichment of the **interferon alpha response** pathway.
- **CORE ENRICHMENT**
    - Indicates whether the gene is part of the **leading-edge subset** (i.e., the most significant contributors to enrichment).
    - **"Yes"** means this gene is a key driver of pathway activation.