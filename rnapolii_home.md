## Integrative Modeling of RNA Polymerase II - an IMP Example

This example utilizes real chemical cross-linking and electron microscopy data to find the most probable location of two domains of RNA Polymerase II. To work through the example on your own system, follow the [download and installation instructions](installation).

The example home directory is:

>IMP_HOME/modules/imp_tutorial/rnapolii

## Background of RNA Polymerase II

RNA Pol II is a eukaryotic complex that catalyzes DNA transcription to create RNA strands.  The complex consists of 12 protein subunits and a total of 550kDa.  


## Integrative Modeling RNA Polymerase II using IMP
Structural modeling using IMP is divided into four stages.  A complete discussion of these is given on the [integrative modeling page](integrative_modeling).  This example will use data from electron microscopy and chemical crosslinking to localize two subunits of RNA Polymerase II (Rpb4, Rpb7) to a static core of ten subunits.

[[images/integrative.png|width=600px]] 

[**Stage 1 - Data Gathering**](Stage_1.Data_Gathering): Collect biophysical data that can be used as structural restraints

[**Stage 2 - Representation**](Stage_2.Representation): Define representations for the RNA Poly II structural model and define each data point as a scoring function.

[**Stage 3 - Sampling**](Stage_3.Sampling): Run a sampling protocol to find good scoring conformations.  

[**Stage 4 - Analysis**](Stage_4.Analysis): Analysis of the good scoring conformations.  Clustering; uncertainty; precision; etc...
