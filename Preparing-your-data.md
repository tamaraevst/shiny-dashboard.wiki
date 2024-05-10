The app assumes that you have the following data:

* Expression matrix in the $m \times n$ form, where $m$ is the number of genes (i.e. genes are rows) and $n$ is the number of samples (i.e. samples are columns). The data may be given in the simple ```.csv``` file. We provide example of such expression data for mice in [example_data/expression_matrix_preprocessed.csv](https://github.com/tamaraevst/shiny-dashboard/blob/main/example_data/expression_matrix_preprocessed.csv) using data by Yang et.al. (see [here](https://www.sciencedirect.com/science/article/pii/S2405471219301152) for more details). Note that we assume you have appropriately pre-processed your expression matrix, by removing genes with noisy and low expressions. 
* KEGG pathway file for your organism of interest. This would typically be a ```.gmt``` file containing all KEGG pathways and a list of genes belonging to them. See [20221221_kegg_mmu.gmt](https://github.com/tamaraevst/shiny-dashboard/blob/main/example_data/20221221_kegg_mmu.gmt) for mouse pathways. 

When you will be using the app, you will also have to provide the organism you are working with (currently we support :mouse: data but other organisms may be easily implemented) and meta-data of your samples. The list of samples in the columns of your expression matrix will usually have some meaning and belong to some groups (e.g. different dosages, time-points and so on). By providing meta-data, you will be specifying which sample belongs to which named group. Using the data of Yang et.al., where each sample corresponds to a different time-point, meta-data would take the following form:

Sample | Timepoint | 
--- | --- |
SRR7624365 | 0h | 
SRR7624366 | 0h |
SRR7624371 | 12h |
SRR7624372 | 12h |
SRR7624375 | 36h |
SRR7624376 | 36h |

Or in ```R```, we may summarise this as follows:

```R
meta <- data.frame(
  srr = colnames(expression.matrix.freeze),
  timepoint = rep(c("0h", "12h", "36h"), each = 2)
)
```