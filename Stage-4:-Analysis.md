Clustering. We use k-means to cluster the good scoring models generated during stage 3 (Sampling). We can choose the number of clusters, and the subunits we want to use to calculate the RMSD, and the number of good scoring solutions. The clustering script will generate a directory, that contains as many subdirectories as the number of clusters queried. Each subdir contains an rmf and a pdb for each structure extracted, a stat file, and the localization densities.


This is the analysis output:

1) (matplotlib plot) rmsd matrix so that one can say how many clusters we have
2) (gnuplot) stat file
3) (chimera and/or vmd) the clustered structures 
4) (chimera) the localization densities
5) precision through subunit RMSD: numbers for the whole proteins
6) (matplotlib plots) precision through residue-wise RMSF: residue level standard deviations of the distance from a median structure
7) accuracy: average rmsd from the target conformation



A) Assessment of exhaustive sampling

1) clustering splitting the data in two halves using nclusters=2 (or nclusters=1) with divided directories and compare the densities obtained byu the two sets of 500 best scoring models.

2) cross-precision calculation to evaluate the rmsd distance between the two sets of best scoring models The cross-precision value should be lower than or comparable to the precision calculated on each set.

B) Clustering (together with localization density calculation) and analysis of the whole set of models

0) remove (or backpup) the directory containing the clusters (ex kmeans_500_10)

run clustering

~/imp-projects/imp-020914/imp-fast-openmpi/setup_environment.sh python clustering.py

run clustering in parallel using openmpi and mpi4py (no mpich, it does not support mpi4py)

change is_mpi=True in the clustering.py script ~/imp-projects/imp-020914/imp-fast-openmpi/setup_environment.sh mpirun -np 16 python clustering.py

1) cluster the whole set of models using a variable number of clusters (nclusters=2,....,10)

2) display the distance matrix to determine the number of clusters needed in clustering.py: load_distance_matrix_file=True, # skip the matrix calcuklation and read the precalculated matrix skip_clustering=False, # skip clustering display_plot=True, # display the heat map plot of the distance matrix exit_after_display=True,

3) display the localization densities calculated by the clustering script automatically

4) calculate the average score and count the cluster members (write a script)

process_output.py -f stat.out -p # print the list of keywords

AVERAGE_RMSD # cluster amplitude (precision of the cluster) GaussianEMRestraint_None # GMM restraint score ISDCrossLinkMS_Data_Score_DSS # XL restraint score ISDCrossLinkMS_Distance_interrb-State:0-1004:med5_1076:med5-1-1-0.01_DSS

ISDCrossLinkMS_Distance_ # this is a distance interrb- # it is between two different rigid bodies (if that was intra, the distance is constant throughout the calculation State:0- # state index (don't care) 1004:med5_1076:med5- # residue pairs 1-1- # sigma parameters 0.01_DSS # psi parameter

ISDCrossLinkMS_Psi_0.01_DSS # intra module psi value ISDCrossLinkMS_Psi_0.1_DSS # inter module psi value ISDCrossLinkMS_Sigma_1_DSS # sigma (structural uncertainty)

SimplifiedModel_Linker_Score_None # sequence connectivity score SimplifiedModel_Total_Score_None # total score rmf_file # original rmf file name rmf_frame_index # original rmf frame number

For example calculate the average total score for the cluster:

process_output.py -f stat.out -s SimplifiedModel_Total_Score_None | grep ">" | awk 'BEGIN{sum=0;n=0};{sum=sum+$2;n=n+1};END{print sum/n}'

or go through all cluster directories and print the average scores

for i in cluster.? ; do cd $i ; echo $i ; process_output.py -f stat.out -s SimplifiedModel_Total_Score_None | grep ">" | awk 'BEGIN{sum=0;n=0};{sum=sum+$2;n=n+1};END{print sum/n}' ; cd ../ ; done

If you want to print the full information of the 10th model in the clustering directory (models are tagged starting from 0!!!!, so 0.rmf3 is the model number one in the stat file) So the following line will get the information for model 9.rmf3 in the cluster directory

process_output.py -f stat.out -n 10

5) count cross-link violations (write a script for that)

You can do it based on this script:

process_output.py -f stat.out -t ISDCrossLinkMS_Distance_

which will print block separated by blank lines of crosslink link distances. Each block is a model. Compare clusters should be done by calculating the average violation per model.

6) precision calculation for each cluster (or the relevant clusters) precision.py

run the precision.py script (can be run in parallel to speed up the distance matrix calculation) change the cluster directory name

~/imp-projects/imp-020914/imp-fast-openmpi/setup_environment.sh python precision.py

it will generate a precision.out in the corresponding cluster directory. The file contains:

... med31 average centroid 34.6184677661 med31 centroid index 6 med31 centroid rmf name ('kmeans_500_2/cluster.0/84.rmf3', 0) tail average centroid 44.7545376743 tail centroid index 1 tail centroid rmf name ('kmeans_500_2/cluster.0/239.rmf3', 0) All average centroid 24.9514101225 All centroid index 1 All centroid rmf name ('kmeans_500_2/cluster.0/239.rmf3', 0) ...

the first line is the precision (ie, the average distance from the median structure, here called cluster centroid) the second is the median index the third is the the name of the rmf file and the frame number corresponding to the median structure

7) root mean square fluctuations for each cluster (or the relevant clusters) rmsf.py this script calculate the median structure

~/imp-projects/imp-020914/imp-fast-openmpi/setup_environment.sh python rmsf.py

8) map the rmsf onto median structure of a cluster high_confidence_structure.py

9) contact map /crosslink satisfaction map XL_table.py

C) Jackknifing

1) cluster the whole set of models using a variable number of clusters (nclusters=2,....,10)

2) cross-precision calculation to evaluate the rmsd distance between the two sets of best scoring models The cross-precision value should be lower than or comparable to the precision calculated on each set.