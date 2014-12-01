# Gaussian Mixture Models

IMP uses Gaussian Mixture Models (GMMs) to representing electron density for fitting structural models to EM maps.  By approximating the elctron density of EM maps and atomic structures by a linear combination of gaussians, one can reduce the number of points to be fit, and the calculation time of the score, by orders of magnitude.  

[[images/em_raw.png|width=250px]]   [[images/em_gmm_50.png|width=250px]]  
_**Left:** Raw EM map at 3.8A of RNA Polymerase II.  **Right:** Map approximated as 50 gaussians_

### Creating GMMs in IMP ###

[In progress...]