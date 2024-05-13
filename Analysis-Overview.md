The flow of the analysis is illustrated in the diagram below:

![](https://github.com/tamaraevst/shiny-dashboard/blob/main/docs/flowdiagram.png)

The analysis is _Principal Component Analysis (PCA) driven_ in the sense that we rank the genes using the results from the PCA. Enrichment analysis is performed based off our knowledge on these PCA ranks. Next, for user-selected enriched pathways, we do differential expression analysis and visualise pathways and fold enrichment on the connected graphs.   

Please refer to the dedicated pages of each of the analyses for further details on the methods used. 


