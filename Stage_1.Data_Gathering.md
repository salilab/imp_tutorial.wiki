## RNA Polymerase II Example:
---
### Stage 1 - Data Gathering
In this stage, we find all available experimental data that we wish to utilize in structural modeling.  In theory, any method that provides information about absolute or relative structural information can be used.  A non-exhaustive list of data currently supported in IMP are listed below.

* Solution X-ray Scattering (SAXS)
* Cysteine cross-linking
* Chemical cross-linking
* Electron Microscopy (2D or 3D maps)
* FRET
* NMR Restraints (CSP, NOE, J-couplings)
* Immunoprecipitation pull-down
* Atomic resolution structures (PDB, RMF from experimental data or homology modelling)

### Data for RNA Polymerase II
The data folder in the rnapolii home directory gives a list of the data included in this example:

* Sequence Information (FASTA File)
* High Resolution Structure (PDB file)
* Electron Density Maps (.mrc, .txt files)

**FASTA File**  
Each residue included in modeling must be explicitly defined in the FASTA text file.  Each individual component (chain) is identified by the string in the FASTA header line.  From _1WCM.fasta.txt_:

```
>1WCM:A
MVGQQYSSAPLRTVKEVQFGLFSPEEVRAISVAKIRFPETMDETQTRAKIGGLNDPRLGSIDRNLKCQTCQEGMNECPGH
FGHIDLAKPVFHVGFIAKIKKVCECVCMHCGKLLLDEHNELMRQALAIKDSKKRFAAIWTLCKTKMVCETDVPSEDDPTQ  
...

>1WCM:B
MSDLANSEKYYDEDPYGFEDESAPITAEDSWAVISAFFREKGLVSQQLDSFNQFVDYTLQDIICEDSTLILEQLAQHTTE
SDNISRKYEISFGKIYVTKPMVNESDGVTHALYPQEARLRNLTYSSGLFVDVKKRTYEAIDVPGRELKYELIAEESEDDS  
...
```
defines two chains with unique IDs of 1WCM:A and 1WCM:B respectively.  The entire complex is 12 chains and 4582 residues.

**PDB File**  
High resolution coordinates for all RNA Pol II chains are found in _1WCM.pdb_. 

![PDB 1WCM](https://github.com/salilab/imp_tutorial/wiki/images/1wcm_core_1png)

**GMM Density Models**
Used for fitting to EM data, [gaussian mixture models](gmm) have been created for individual subunits and are located in their respective _.mrc_ and _.txt_ files. These contain the weight, center, and covariance matrix of each gaussian used to approximate that subunits' density.  

**Chemical Cross-Links**  
Chemical cross-linking data is located in _polii_xlinks.csv_ and _polii_juri.csv_.  These files are four columns, containing the protein and residue number for each of the two linker residues.

```
prot1,res1,prot2,res2
Rpb1,34,Rpb1,49
Rpb1,101,Rpb1,143
Rpb1,101,Rpb1,176
```
The length of the cross link, 21 angstroms, is hard-coded into the modeling script.


**EM Maps**  
The raw EM map is stored in _emd_1883.map.mrc_.  It has been previously converted to a [gaussian mixture model](gmm) for faster sampling.  The weight, center, and covariance matrix of each gaussian used to approximate the original EM density. 

---

With data gathered, we can now proceed to [Stage 2: Representation](Stage_2.Representation)

---
[RNA Poly II Home](rnapolii)  
[Tutorial Home](home)