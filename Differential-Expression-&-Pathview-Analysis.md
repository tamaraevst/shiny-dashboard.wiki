## Differential Expression Analysis

Differential Expression (DE) analysis is performed on the subset of genes from the user-specified pathway. We utilise DESeq2 algorithm, allowing for estimation of variance-mean dependence in gene across group comparisons (e.g. 'control' vs 'treated'). Fold change of genes and their statistical significance is determined following the model using the negative binomial distribution. For more details on the algorithm, see:

1) Michael I Love, Wolfgang Huber, Simon Anders: [Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2](https://pubmed.ncbi.nlm.nih.gov/25516281/) - for the manuscript and technical details
2) [Differential gene expression analysis based on the negative binomial distribution] (https://bioconductor.org/packages/release/bioc/html/DESeq2.html) - for the code use and documentation. 

## Pathway Visualisation 

Having analysed the DE of genes in the selected pathway, we can visualise the pathway using downloaded images from KEGG and annotation code provided by [Pathview](https://bioconductor.org/packages/release/bioc/html/pathview.html). The dashboard interface allows the user to interact with the diagram nodes, representing genes, to further extract information on their statistical significance from DE analysis. 
