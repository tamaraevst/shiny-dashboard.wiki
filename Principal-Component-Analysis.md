## Brief overview of Principal Component Analysis (PCA) 
The key goal of Principal Component Analysis is to extract the most important information on the given observations (e.g. biological samples) dependent on some variables (e.g. genes), which are usually inter-correlated. This is done by transforming the variables onto a new coordinate system such that the directions (principal components or PCs for short) capture the largest variations. These PCs constitute an orthonormal basis in which different individual dimensions of the data are linearly uncorrelated. Usually most of the variation is contained within the first three PCs (PC1, PC2 and PC3). 

In the analyses, we perform PCA on the normalised expression matrix $X$ (i.e centred around zero and given a unit variance). In our notation, PCA is obtained from the singular-value decomposition (SVD) of the original data:

$$X = P \Lambda^{1/2} Q^T,$$

where 

* $P$ are the normalized eigenvectors of matrix $XX^T$ (columns of $P$ are called the _left singular vectors of_ $X$). By normalised eigenvectors we mean: $P^T P = I$. 
* $Q$ are the normalized eigenvectors of the correlation matrix $X^TX$ (columns of $Q$ are called the _right singular vectors of_ $X$). 
* $\Lambda^{1/2} = \Delta$, where $\Lambda$ is the diagonal matrix of the eigenvalues of the correlation matrix $XX^T$. 

Now, once we have found such SVD, we are done. In particular, in the language of PCA, the transformed data onto PCs or, equivalently, the scores $F$ are given by:

$$F = P \Lambda^{1/2} = P \Lambda^{1/2} Q^T Q = XQ \quad (1)$$

The scores give the length of the projections of the observations on the components, whilst the matrix $Q$ in Eq.(1) above is called the _loading matrix_ and may be used to find the original matrix via: $X = FQ^T$. The variance (standard deviation squared) in each direction of the components is encoded in the eigenvalues; for PC1 the variance will be given by $\lambda_{11}$ eigenvalue and so on. 

## Contribution of an observation to a principal component

From the definition of $F$ (see Eq.(1)) and the fact that $P^T P = I$, we it is trivial to prove that $F^T F = \Lambda$. In words, the eigenvalue associated to a principal component is equal to the sum of the squared factor scores for this component. This means the importance of an observation for a principal component may be naturally obtained as the ratio of the squared factor score of the given observation and the eigenvalue associated with that component. This equates to the following form:

$$C_{i, l} = \frac{f_{i, l}^2}{\lambda_l}, \quad (2)$$ 

where

* $i$ is the observation,
* $l$ is the principal component, 
* $f_{i, l}$ is the factor score of the observation at the chosen PC, 
* $\lambda_l$ is the eigenvalue associated with the PC.

If we want to calculate the individual contributions to more than one PC, we can simply use the same definition as above in Eq.(2), except use the ratio of the sum of factor scores for given principal components and the sum of their eigenvalues. 

## PCA on samples 
Assuming $X$ is the expression matrix, as described in Section [Data](https://github.com/tamaraevst/shiny-dashboard/wiki/Data), when we perform the PCA on samples, this means that we are computing the PCs of the transpose of the original matrix, i.e. matrix $X^T$. We therefore find the principal components summarising the key variations in the gene expression across samples or groups of samples (which are specified in the meta-data). This means that by plotting the new variables on the principal component axes, we are able to see what samples cluster together with each other. The number of genes $N$ that are used to find the principal components is user-specifiable; for instance, $N=500$ would correspond to the top 500 genes, which are the first 500 genes with the largest cumulative expression across all given samples:

$$\text{cumulative expression of gene } i = \sum_{j=1}^{n} x_{ij},$$

where

* $x_{ij}$ are the entries of the original expression matrix $X$,
* $n$ is the number of samples.

 ## PCA on genes
Contrary to the PCA on samples, when performing PCA on genes, we deal directly with the original expression matrix $X$ (rather than its transpose). Therefore, we measure the variance across individual gene expression and transform the samples onto a new coordinate system. This approach is not commonly used in gene analyses, as it assumes that genes become observations (rather than samples). However, this PCA may uncover genes with large expression levels and we include it in the app for completeness. 

 ## Further reading on PCA
1) Herve Abdi and Lynne J. Williams: [Principal component analysis](http://staff.ustc.edu.cn/~zwp/teach/MVA/abdi-awPCA2010.pdf)
2) Jon Shlens: [A tutorial on principal component analysis: Derivation, Discussion and Singular Value Decomposition](https://www.cs.princeton.edu/picasso/mats/PCA-Tutorial-Intuition_jp.pdf)
3) Markus Ringnér: [What is principal component analysis?](https://www.nature.com/articles/nbt0308-303) 