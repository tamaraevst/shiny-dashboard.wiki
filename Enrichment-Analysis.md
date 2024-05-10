## Overview of implementation 
Having performed Principal Component Analysis on the samples, we now rank the genes based off their loading values. Note that a negative loading means an inverse correlation of the gene with the PC, whilst a positive loading - a positive one. The ranked list of genes is then used in fast Gene Set Enrichment Analysis (fGSEA). The user is able to get all the necessary information about (1) enrichment scores of all pathways (2) p-values of enriched pathways (in this implementation computed via adaptive multi-level split Monte Carlo scheme) (3) size of pathways (4) leading edge genes corresponding to the subset of genes at which the enrichment score reaches its maximum.

***Remark***: from Enrichment Analysis the subsequent analyses on Differential Expression (DE) and Pathway Visualisation are performed using the genes from selected enriched pathways. These pathways are specified by the user depending on their needs. Therefore, it is important to understand that the DE analysis is done on the portion of the genes from the data-set. 

## Further information about GSEA algorithm 
1) Aravind Subramanian, Pablo Tamayo, Vamsi K. Mootha, Sayan Mukherjee, Benjamin L. Ebert, Michael A. Gillette, Amanda Paulovich, Scott L. Pomeroy, Todd R. Golub, Eric S. Lander, Jill P. Mesirov: [Gene set enrichment analysis: A knowledge-based approach for interpreting genome-wide expression profiles](https://www.pnas.org/doi/10.1073/pnas.0506580102#body-ref-ref7)

## Further information on fGSEA algorithm
1) Gennady Korotkevich, Vladimir Sukhov, Nikolay Budin, Boris Shpak, Maxim N. Artyomov, Alexey Sergushichev: [Fast gene set enrichment analysis](https://www.biorxiv.org/content/10.1101/060012v3)
2) Repository of fGSEA: [https://github.com/ctlab/fgsea](https://github.com/ctlab/fgsea)