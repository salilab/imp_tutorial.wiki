## A Worked Example of Model Building in IMP

The Integrative Modeling Platform (IMP) was created and is maintained by the [lab of Andrej Sali](http://www.salilab.org).  It is designed as an engine for creating the best fit structural models to explain sparse and noisy data from multiple sources and heterogeneous samples.  It has been successful in determining the structures of macromolecular complexes such as the Nuclear Pore Complex, the Spindle Pole Body, the Proteasome, the eukaryotic Initiation Factor 3, and others.

## Goal of this tutorial
The tutorial will demonstrate an example of Integrative Modeling of a Macromolecular Complex. It will show how to define a representation for the model, setup the scoring function, sample and analyze the results of the modeling run. 
[This tutorial](RNA Pol II stalk) will cover model building using the higher level Python Modeling Interface (PMI), which is meant to greatly streamline the use of IMP.

## Installation
To run the tutorial scripts locally, you will first need to [install IMP and dependencies](installation). 

### IMP Basics
IMP basic functionalities can be considered as a "modeling language", consisting of primitives (Particles), restraints, constraints, decorators, samplers, movers, and input/output interfaces. This low level language enables the developer to build his own scripts, biological applications and modeling software.  A basic understanding of IMP and integrative modeling is recommended, but not required for using the tutorial. 

* [Integrative Modeling](http://integrativemodeling.org/nightly/doc/html/introduction.html): Describes the theory and general workflow of integrative modeling  
* [Basic IMP Tutorials](https://salilab.org/imp/2.3.1/doc/tutorial/): These exercises introduce the functions and classes in IMP and walk through building and manipulation of simple systems of particles and restraints.

### Worked Example System:  Modeling RNA Polymerase II stalk

[[images/integrative.png|width=600px]] 

This [example](RNA Pol II stalk) walks through the four stages of integrative modeling on an example biological complex with atomic resolution structures, chemical crosslinking data and an electron microscopy density map. The example will go through the modeling of the stalk of RNA Polymerase II, consisting of two subunits: Rpb4 and Rpb7.


