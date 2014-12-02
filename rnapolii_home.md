## Integrative Structure Modeling of RNA Polymerase II complex - an IMP Example

This example utilizes chemical cross-linking coupled with mass spectrometry, negative-stain electron microscopy (EM), and x-ray crystallography data to determine the localization of two subunits of RNA Polymerase II. We will try to reconstruct the stalk of the complex, comprising of subunits Rpb4 and Rpb7, hypothesizing that we know already the structure of the remaining 10-subunit complex. The example can be easily generalized to any other set of subunits. To work through the example on your own system, first [download IMP and its dependencies](installation) and then download the input files, either by [cloning the github repository](https://github.com/salilab/imp_tutorial/) or by [downloading the zip file](https://github.com/salilab/imp_tutorial/archive/master.zip).

## Background of RNA Polymerase II

[RNA Pol II](http://en.wikipedia.org/wiki/RNA_polymerase_II) is a eukaryotic complex that catalyzes DNA transcription to synthesize mRNA strands.  The yeast complex consists of 12 protein subunits, for a total mass of 550kDa.  


## Integrative Modeling RNA Polymerase II using IMP
Structural modeling using IMP is divided into four stages.  A complete discussion of these is given on the [integrative modeling page](integrative_modeling).  This example will use data from chemical cross linking, EM and x-ray crystallography to localize two subunits of RNA Polymerase II (Rpb4, Rpb7) to a static core of ten subunits.

[[images/integrative.png|width=600px]] 

[**Stage 1 - Data Gathering**](Stage_1.Data_Gathering): Collect biophysical data that can be used as structural restraints and constraints

[**Stage 2 - Representation**](Stage_2.Representation): Define representations for the RNA Poly II structural model and define each data point as a scoring function.

[**Stage 3 - Sampling**](Stage_3.Sampling): Run a sampling protocol to find good scoring conformations.  

[**Stage 4 - Analysis**](Stage_4.Analysis): Analysis of the good scoring conformations.  Clustering; uncertainty; precision; etc...