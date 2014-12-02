# Welcome to the IMP Tutorial!

The Integrative Modeling Platform was created and is maintained by the [lab of Andrej Sali](www.salilab.org).  It is designed as an engine for creating the best fit structural models to explain sparse and noisy data from multiple sources and heterogeneous samples.  It has been successful in determining the structures of macromolecular complexes such as the Nuclear Pore Complex, the Spindle Pole Body, the Proteasome, the eukaryotic Initiation Factor 3, and others.

## Installation
To run the tutorial scripts locally, [install IMP](installation). 

### IMP Basics
IMP basic functionalities can be considered as a "modeling language", consisting of primitives (Particles), restraints, constraints, decorators, samplers, movers, and input/output interfaces. This low level language enables the developer to build his own scripts, biological applications and modeling software.
* [Integrative Modeling](http://integrativemodeling.org/nightly/doc/html/introduction.html): Describes the theory and general workflow of integrative modeling  
* [The basics of IMP](imp): Introduces the functionality of IMP and walks through building and manipulation of simple systems of particles.

### Example System:  Modeling RNA Polymerase II

[[images/integrative.png|width=600px]] 

The [RNA Pol II example](rnapolii_home) walks through the four stages of integrative modeling on an example biological complex with atomic resolution structures, chemical crosslinking data and an electron microscopy density map.

* [RNA Pol II Homepage](rnapolii_home)
* [Stage 1 - Gathering of data](Stage_1.Data_Gathering)
* [Stage 2 - Representation of subunits and translation of the data into spatial restraints](Stage_2.Representation)
* [Stage 3 - Sampling the configurations](Stage_3.Sampling)
* [Stage 4 - Analysis of results](Stage_4.Analysis)






