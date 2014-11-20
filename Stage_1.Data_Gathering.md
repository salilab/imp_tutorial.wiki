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

**FASTA File**
Each residue included in modeling must be explicitly defined in the FASTA text file.  Each individual component (chain) is identified by the string in the FASTA header line.  From 1WCM.fasta.txt:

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
defines two chains with unique IDs of 1WCM:A and 1WCM:B respectively.