## Post-clustering analysis
In this stage we perform post-clustering analysis, determining the within-group precision and between-group similarity. These metrics can provide evidence of the accuracy of the clustering - meaning, to what degree the clusters truly represent the most likely set of configurations given the limited information used in the scoring functions.

### Determining cluster precision (precision_rmsf.py)

The `precision_rmsf.py` script can be used to determine the within- and between-cluster RMSD (i.e., precision). To run, use
```
python precision_rmsf.py
```
It will generate `precision.*.*.out` files in the `kmeans*` subdirectory containing precision information in text format, while in each cluster directory it generates `.pdf` files showing the within-cluster residue mean square fluctuation. In a similar way to earlier scripts, subsets of the structure can be selected for the calculation - in this case, we select the Rpb4 and Rpb7 subunits.

### Accuracy evaluation (accuracy.py)
We have provided a script to evaluate the accuracy of a model against a native configuration. When run, it will enumerate the structures in the first cluster and print the average and minimum distance between those structures and a given reference model. This is useful for benchmarking (but obviously is of no use when we don't know the 'real' structure).

To run, use
```
python accuracy.py
```

### Determining sampling exhaustiveness
We can also determine sampling exhaustiveness by dividing the models into multiple sets and perform clustering on each set separately, and comparing the clusters. If the sampling is exhaustive, then similar clusters should be obtained from each independent set, and the inter-cluster precision between two equivalent clusters should be very low.