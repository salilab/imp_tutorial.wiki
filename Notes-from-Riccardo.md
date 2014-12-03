IMP and IMP.pmi tutorial

Topics: 

* 0) Intro to structure modeling (Rick)
* -- 4 stages
* -- bayesian scoring functions
* -- EM and crosslinks
* -- Applications

* Basic IMP language (30min) Ben
* -- particles
* -- model
* -- decorators (coordinates, radii)
* -- restraints
* -- sampling
* -- what is an rmf
* small example: define two-three particles, decorate, assign restraints and movers, MC, plot the trajectories.

PMI - 2 slides - Charles
PMI now wraps IMP basic language using a meta language. PMI is a repository of standardized protocols that are used for integrative modeling. It’s experimental so it is supposed to change, not completely tested, interface is not ready.

* System introduction - Rick
* -- Based on RNA Pol II IMP.pmi modeling (see corresponding github repository)
* -- modeling Rrp4 and Rrp7 using EM (Cramer) and two crosslink datasets (Trnka and Chen).


* Demonstration
* Modeling script
* -- Explaining input data  
* -- Explaining restraints 
* -- Representation (resolution, rigid bodies, super rigid bodies, model densities)
* -- Sampling (simulated annealing on a single CPU)

* Directory structure and output
* -- run the scripts
* -- go through the directory structure
* -- go through the output and analysis files ( use chimera and process_output.py )

* Analysis
* -- clustering, precision, rmsf, contact map (?), and accuracy (making plots for all of them)
* -- change the scripts




The tutorial should run on a single CPU for no more than 20 min and gives 
reasonable results that can be analysed. 

* Main TODO:
* -- pipe delimited table (reader/writer class with defaults, check consistency, manipulate)
* -- produce tutorial material:

* ---- wiki page in github 
* ---- slides
* ---- documented scripts

* -- scripts should be: 1) data collection, 2) sampling, 3) analysis  
* -- simplify the scripts

* -- library dependencies
* ---- IMP binary
* ----- isd_emxl
* ---- scikit
* ---- matplotlib
* ---- numpy
* ---- scipy
* ---- biopython
* ---- chimera
* ---- yaml (possibly, for restraint specification)
* -- commented script
* -- think about a nice interface that can be edited by the users, even if they’re not Python     programmers (maybe change the interface to make it easier)
* -- Web Page (github wiki)
* -- Slides
