## Cross-linking in IMP

Chemical and cysteine cross-linking (XL) are modeled in IMP using a [Bayesian formulation](Bayesian) that takes into account cross-linking rate, experimental ambiguity, false-positive rate and experimental error.  

In general, cross links will be observed for a given structure if two reactive sites are in close enough proximity to be spanned by a linker.  Whether a single cross link will actually be observed experimentally also depends upon the XL rate/observation time, positional variability between the two sites, ambiguity from overlapping MS peaks, etc...

Detailed discussion of the Bayesian implementation of cysteine cross-linking can be found here: [Molnar, et. al. _Structure_, **22**, 1239–1251, 2014](http://salilab.org/pdf/Molnar_Structure_2014.pdf)

**Representation**

Cross links are evaluated at the residue level ([resolution](resolution)=1).  