## Resolution in IMP

**Resolution** defines the coarse-graining used to both sample a model and evaluate restraints.  IMP supports the use of multiple and overlapping resolution levels for the same model.

_Resolution = 0_ refers to atomic resolution, while _Resolution = 1_ and above specify the number of residues modeled per bead. Utilizing multiple resolutions allows both for enhanced sampling of poorly defined regions, as well as appropriate consideration of each restraint.  For example, [cross-links](Cross linking) are calculated at the residue level (_Resolution = 1_), while excluded volume is calculated at lower resolutions (_Resolution = 5_ or _10_).

[Picture of some protein at multiple resolutions]

**Gaussian Mixture Models**  
A special case of resolution is electron density, which can be represented as a [Gaussian mixture model](gmm).  This is used, at present, exclusively for scoring overlap with EM maps.