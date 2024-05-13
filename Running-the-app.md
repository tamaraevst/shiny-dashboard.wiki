To run the app, you should first prepare your data as outlined [here](https://github.com/tamaraevst/shiny-dashboard/wiki/Preparing-your-data) or use the example provided. Further, you should make sure you have all the dependencies installed as outlined in the [README.md](https://github.com/tamaraevst/shiny-dashboard) file. 

If you are using your own data, you will need to modify the following lines in the ```app.R```:

(I)

```R
expression.matrix.freeze <- as.matrix(read.csv(
  "expression_matrix_preprocessed.csv",
  sep = ",", row.names = 1
))
```

replacing it with the path to your expression matrix,

(II) 

``` R 
meta <- data.frame(
  srr = colnames(expression.matrix.freeze),
  timepoint = rep(c("0h", "12h", "36h"), each = 2)
)
```

replacing it with the relevant meta data for your example,

(III) 

``` R
gmt.file <- file.path("./20221221_kegg_mmu.gmt")
```

replacing it with your own KEGG pathways file,

Alternatively, you can use the example provided in the ```example_data``` folder. Simply run ```Rscript app.R``` to launch your app! 