## IMP Topology File

The topology file stores the basic information needed to create a structural model in IMP using PMI.  The model is comprised of individual **components** identified by chain, however individual **domains** may be created that are subsets of these components.

### Setting Up System Topology

The system topology is set via a pipe-delimited file. 

This example file can be found in the [RNA Polymerase II example](rnapolii_home)

_rnapolii/data/topology.txt_
```
|directories|
|pdb_dir|./|
|fasta_dir|./|
|gmm_dir|./|

|topology_dictionary|
|component_name|domain_name|fasta_fn|fasta_id|pdb_fn|chain|residue_range|pdb_offset|bead_size|em_residues_per_gaussian|
|Rpb1 |Rpb1_1|1WCM_new.fasta.txt|1WCM:A|1WCM_map_fitted.pdb|A|1,1140   |0|10|0 |
|Rpb1 |Rpb1_2|1WCM_new.fasta.txt|1WCM:A|1WCM_map_fitted.pdb|A|1141,1274|0|10|0 |
|Rpb1 |Rpb1_3|1WCM_new.fasta.txt|1WCM:A|1WCM_map_fitted.pdb|A|1275,-1  |0|10|0 |
|Rpb2 |Rpb2_1|1WCM_new.fasta.txt|1WCM:B|1WCM_map_fitted.pdb|B|1,1102   |0|10|0 |
|Rpb2 |Rpb2_2|1WCM_new.fasta.txt|1WCM:B|1WCM_map_fitted.pdb|B|1103,-1  |0|10|0 |
|Rpb3 |Rpb3  |1WCM_new.fasta.txt|1WCM:C|1WCM_map_fitted.pdb|C|all      |0|10|0 |
|Rpb4 |Rpb4  |1WCM_new.fasta.txt|1WCM:D|1WCM_map_fitted.pdb|D|all      |0|10|40|
|Rpb5 |Rpb5  |1WCM_new.fasta.txt|1WCM:E|1WCM_map_fitted.pdb|E|all      |0|10|0 |
|Rpb6 |Rpb6  |1WCM_new.fasta.txt|1WCM:F|1WCM_map_fitted.pdb|F|all      |0|10|0 |
|Rpb7 |Rpb7  |1WCM_new.fasta.txt|1WCM:G|1WCM_map_fitted.pdb|G|all      |0|10|40|
|Rpb8 |Rpb8  |1WCM_new.fasta.txt|1WCM:H|1WCM_map_fitted.pdb|H|all      |0|10|0 |
|Rpb9 |Rpb9  |1WCM_new.fasta.txt|1WCM:I|1WCM_map_fitted.pdb|I|all      |0|10|0 |
|Rpb10|Rpb10 |1WCM_new.fasta.txt|1WCM:J|1WCM_map_fitted.pdb|J|all      |0|10|0 |
|Rpb11|Rpb11 |1WCM_new.fasta.txt|1WCM:K|1WCM_map_fitted.pdb|K|all      |0|10|0 |
|Rpb12|Rpb12 |1WCM_new.fasta.txt|1WCM:L|1WCM_map_fitted.pdb|L|all      |0|10|0 |
```
* **directories**: Lists paths (relative to the topology file) where various inputs can be found.
* **component_name**: Name of the component (chain).  Serves as the parent hierarchy for this structure.
* **domain_name**: Allows subdivision of chains into individual domains. See note below.
* **fasta_fn**: Name of FASTA file containing this component.
* **fasta_id**: String found in FASTA sequence header line.
* **pdb_fn**: Name of PDB file with coordinates (if available).
* **chain**: Chain ID of this domain in the PDB file.
* **residue_range**: Comma delimited pair defining range. -1 = last residue. all = [1,-1]
* **pdb_offset**: Offset to sync PDB residue numbering with FASTA numbering.
* **bead_size**: The size (in residues) of beads used to model areas not covered by PDB coordinates.
* **em_residues**: The number of Gaussians used to model the electron density of this domain.  Set to zero if no EM fitting will be done.

---

\* **Note on Domain Selection** 
A model consists of a number of individual units, referred to as domains.  Each domain can be an individual chain, or a subset of a chain, and these domains are used to set rigid body movers.  A chain may be separated into multiple domains if the user wishes different sections to move independently, and/or analyze the portions separately.  

===
Back to [[Stage 2: Representation]]  
Start of [RNA Polymerase II example](rnapolii_home)