## Brief review of Principal Component Analysis (PCA) 
The key goal of Principal Component Analysis is to extract the most important information on the given observations (e.g. gene data), which are usually inter-correlated. This is done by transforming the observations onto a new coordinate system such that the directions (principal components or PCs for short) capture the largest variations. These PCs constitute an orthonormal basis in which different individual dimensions of the data are linearly uncorrelated. Usually most of the variation is contained within the first three PCs (PC1, PC2 and PC3). 

In the analyses, we perform PCA on the normalised expression matrix $X$ (i.e centred around zero and given a unit variance). In our notation, PCA is obtained from the singular-value decomposition (SVD) of the original data:

$X = P \Lambda^{1/2} Q^T$, where 

* $P$ are the normalized eigenvectors of matrix $XX^T$ (columns of $P$ are called the _left singular vectors of_ $X$). By normalised eigenvectors we mean: $P^T P = I$. 
* $Q$ are the normalized eigenvectors of correlation matrix $X^TX$ (columns of $Q$ are called the _right singular vectors of_ $X$). 
* $\Lambda^{1/2} = \Delta$, where $\Lambda$ is the diagonal matrix of the eigenvalues of the correlation matrix $XX^T$. 

Now, once we have found such SVD, we are done. In particular, in the language of PCA the scores $F$ are given by:

$F = P \Lambda^{1/2} = P \Lambda^{1/2} Q^T Q = XQ$   (1)

They are called _scores_ as they give the values of the projections of the observations (i.e. data) on the principal components (as illustrated by the equation (1) above). The factor scores give the length of the projections of the observations on the components. The matrix $Q$ is called the _loading matrix_ and may be used to find the original matrix via: $X = FQ^T$. 

## Contribution of an observation to a principal component

From the definition of $F$ (see (1)) and the fact that $P^T P = I$, we can see that $F^T F = \Lambda$. In words, the eigenvalue associated to a principal component is equal to the sum of the squared factor scores for this component. This means the importance of an observation for a principal component may be naturally obtained as the ratio of the squared factor score of the given observation by the eigenvalue associated with that component. This equates to the following form:

$C_{i, l} = \frac{f_{i, l}^2}{\lambda_l}$, where

* $i$ is the observation,
* $l$ is the principal component, 
* $f_{i, l}$ is the factor score of the observation at the chosen PC, 
* $\lambda_l$ is the eigenvalue associated with the PC.
