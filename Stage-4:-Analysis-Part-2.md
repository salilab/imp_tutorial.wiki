## Post-clustering analysis
In this stage we perform post-clustering analysis, determining the within-group precision and between-group similarity. These metrics can provide evidence of the accuracy of the clustering--meaning, to what degree the clusters truly represent the most likely set of configurations given the limited information used in the scoring functions.

### Determining cluster precision (precision_rmsf.py)


## Additional analysis we can do

### Accuracy evaluation (accuracy.py)
We have provided a script to evaluate the accuracy of a model against a native configuration.

### Determining sampling exhaustiveness
We can also determine sampling exhaustiveness by dividing the models into multiple sets and perform clustering on each set separately, and comparing the clusters.  