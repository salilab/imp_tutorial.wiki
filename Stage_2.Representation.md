## RNA Polymerase II Example:
---
### Stage 2 - Representation of subunits and translation of the data into spatial restraints

In this stage, we will initially define a representation of the system. Afterwards, we will convert the data into spatial restraints.  This is performed using the script _./modeling/modeling.py_ and uses the [topology file](topology_file), _topology.txt_, to define the system components and their representation parameters.







### Setting up Model Representation in IMP

**Representation** 
Very generally, the representation of a system is defined by all the variables that need to be determined based on input information, including the assignment of the system components to geometric objects (e.g. points, spheres, ellipsoids, and 3D Gaussian density functions). Our RNA Pol II representation employs spherical beads of varying sizes and 3D Gaussians, which coarsen domains of the complex using several resolution scales simultaneously. The spatial restraints discussed below will be applied to individual resolution scales as appropriate. Beads and Gaussians of a given domain were arranged into either a rigid-body or a flexible string, based on the available crystallographic structures and comparative models. In a rigid-body, all the beads and the Gaussians of a given domain have their relative distances constrained during configurational sampling, while in a flexible string the beads and the Gaussians are restrained by the sequence connectivity. 

![Multi-scale representation of Rrp1 subunit of the RNA Pol II complex](image/Multi-scale_representation.png)

**Electron Density as Gaussian Mixture Models**  
[Gaussian mixture models](gmm) (GMMs) are used to greatly speed up scoring by approximating the electron density of individual subunits and experimental EM maps.  A GMM has been created for the experimental density map, and is stored in _emd_1883.map.mrc.gmm_50.mrc_.  The weight, center, and covariance matrix of each gaussian used to approximate the original EM density can be seen in the corresponding _.txt_ file.  
[[images/em_raw.png|width=250px]]  [[images/em_gmm_50.png|width=250px]]  
_EM raw data (left) and represented as a 50 gaussian mixture model (right)_

All subunits that will be scored using the EM density must be approximated as GMMs. This can be done automatically in the [topology file](topology_file). The tutorial has already created these for Rpb4 and Rpb7 and are located in their respective _.mrc_ and _.txt_ files. 


The script _./modeling/modeling.py_ sets up the representation of the system and subsequently performs [sampling](Stage_3.Sampling))



**Header**  
The header section defines the files used in model building and restraint generation.

```python
#---------------------------
# Set up Input Files
#---------------------------
datadirectory = "../data/"
topology_file = datadirectory+"topology.txt"
target_gmm_file = datadirectory+'emd_1883.map.mrc.gmm.50.txt'
```
The first section defines where input files are located.  The [_topology_file_](topology_file) defines how the system components are structurally represented. _target_gmm_file_ stores the EM map for the entire complex, which has already been converted into a [Gaussian mixture model](gmm).

```python
#--------------------------
# Set MC Sampling Parameters
#--------------------------
num_frames = 20000
num_mc_steps = 10
```
MC sampling parameters define the number of frames (model structures) which will be outputted during sampling. _num_mc_steps_ defines the number of Monte Carlo steps between outputted frames.  This setup would then encompass 200000 MC steps in total. 

```python
#--------------------------
# Create movers
#--------------------------
rbmaxtrans = 2.00
fbmaxtrans = 3.00
rbmaxrot = 0.04
rigid_bodies = [["Rpb4"],
                ["Rpb7"]]
super_rigid_bodies = [["Rpb4","Rpb7"]]
chain_of_super_rigid_bodies = [["Rpb4"],
                               ["Rpb7"]]
```
The movers section defines movement parameters and hierarchies of movers.  _rbtrans_ and _fbtrans_ set the maximum translation (in angstroms) allowed per MC step. _rbmaxrot_ is the maximum rotation for rigid bodies in radians?  
_rigid_bodies_ is a python list defining the components that will be moved as rigid bodies.  Components must be identified by the _domain_name_
_super_rigid_bodies_ defines sets of rigid bodies that will move together in a subsequent super rigid body step.
_chain_of_super_rigid_bodies_ sets the connectivity of the rigid bodies? (/\/\/\ But this example has a list of two rigid bodies?? /\/\/\)

***Build the Model Representation***
The next bit of code takes the input files and creates an IMP hierarchy based on the given topology, rigid body lists and data files

```python
# Initialize model
m = IMP.Model()

# Create list of components from topology file
topology = IMP.pmi.topology.TopologyReader(topology_file)
domains = topology.component_list

bm = IMP.pmi.macros.BuildModel(m,
                    component_topologies=domains,
                    list_of_rigid_bodies=rigid_bodies,
                    list_of_super_rigid_bodies=super_rigid_bodies,
                    chain_of_super_rigid_bodies=chain_of_super_rigid_bodies)

representation = bm.get_representation()
```
The representation object is the list of molecular hierarchies that define the model that are passed to subsequent functions

```python
# Randomize the initial configuration before sampling
representation.shuffle_configuration(50)

bm.scale_bead_radii(40,0.8)
```
The first line randomize the initial configuration to remove any bias from the initial starting configuration read from input pubs. Since each subunit is composed of rigid bodies (i.e., beads constrained in a structure) and flexible beads, the configuration of the system is initialized by placing each rigid body and each bead randomly in a box with a side of 50 Angstrom, and far from each other enough to prevent any steric clash. The Rigid bodies are also randomly rotated.  

The second line is used to scale the excluded volume of large coarse grained beads. In some cases, coarse graining based on the number of residues is not doing a good job in capturing the excluded volume radius of a domain. This function helps to customize the coarse graining by scaling the initial values.

**Define degrees of freedom**
```python
# Add default mover parameters to simulation
representation.set_rigid_bodies_max_rot(rbmaxrot)
representation.set_floppy_bodies_max_trans(fbmaxtrans)
representation.set_rigid_bodies_max_trans(rbmaxtrans)
```
Each representation can have its own set of mover parameters.  Here, we add them to the object.

```python
# These lists define what objects are sampled and what objects produce output
outputobjects = []
sampleobjects = []

# Add the movers to the sample and representation lists
outputobjects.append(representation)
sampleobjects.append(representation)
```
We would like to both sample, and output the positions of the structural model.  Therefore, they must be added to both the output and sample lists. 

---

### Set up Restraints

After defining the representation of the model, we define the restraints by which the individual structural models will be scored.

**Excluded Volume Restraint**
```python
ev = IMP.pmi.restraints.stereochemistry.ExcludedVolumeSphere(representation,resolution=10)

# Add to the model and append to output objects
ev.add_to_model()
outputobjects.append(ev)
```
The excluded volume restraint is calculated at [resolution](resolution) 10 (10 residues per bead)


**Crosslinks**

A [crosslinking restraint](Cross Linking) is implemented as a sigmoidal restraint between two residues.  The two residues are each defined by the protein (component) name and the residue number.  The format of the input file containing these restraints must be explicitly defined the format of the [input data file](Stage_1.Data_Gathering).

```python
# Define format of cross-link data files.
columnmap={}
columnmap["Protein1"]="pep1.accession"
columnmap["Protein2"]="pep2.accession"
columnmap["Residue1"]="pep1.xlinked_aa"
columnmap["Residue2"]="pep2.xlinked_aa"
columnmap["IDScore"]=None
columnmap["XLUniqueID"]=None
```

```python
ids_map=IMP.pmi.tools.map()
ids_map.set_map_element(1.0,1.0)
xl1 = IMP.pmi.restraints.crosslinking.ISDCrossLinkMS(simo,
                                   datadirectory+'polii_xlinks.csv',
                                   length=21.0,            
                                   slope=0.01,
                                   columnmapping=columnmap,
                                   ids_map=ids_map,
                                   resolution=1.0,          
                                   label="Trnka",
                                   csvfile=True)

xl1.add_to_model()   
```
An object _xl1_ for this crosslinking restraint is created and then added to the model.
* _length_: Mean length of the crosslink
* _slope_: Slope of linear energy function added to sigmoidal restraint (in kcal/angstrom)???
* _columnmapping_: Defining the structure of the input file
* _ids_map_: ??
* _resolution_: The resolution at which the restraint is evaluated. 1 = residue level
* _label_: Label of the cross links (why needed?)

```python       
xl1.set_psi_is_sampled(True)   
psi=xl1.get_psi(1.0)[0]        
psi.set_scale(0.05)
```
Here is where the Bayesian component is defined.  The uncertainty parameter, psi, will be sampled by the system.

```python
# Since we are sampling psi, crosslink restraint must be added to sampleobjects
sampleobjects.append(xl1)
outputobjects.append(xl1)
```

**EM Restraint**

```python
# optimize a bit before adding the EM restraint
representation.optimize_floppy_bodies(10)
```
I don't know why this is necessary...so Riccardo or Charles put something here.

```python
resdensities = bm.get_density_hierarchies([t.domain_name for t in domains])
mass = sum((IMP.atom.Mass(p).get_mass() for h in resdensities for p in IMP.atom.get_leaves(h)))

gemt = IMP.pmi.restraints.em.GaussianEMRestraint(resdensities,
                                                 target_gmm_file,
                                                 target_mass_scale=mass,
                                                 slope=0.000001,           # What is this slope?
                                                 target_radii_scale=3.0)   # What is this scale?
gemt.add_to_model()
```
To weight the EM restraint properly:  (what values and why this?  Is it arbitrary?)

```python
gemt.set_weight(100.0)
```
and then add it to the output object.  Nothing is being sampled, so it does not need to be added to sample objects.
```python
outputobjects.append(gemt)
```

---

Completion of these steps sets the energy function.  The next step is [Stage 3: Sampling](Stage_3.Sampling)

---
[RNA Poly II Home](rnapolii)  
[Tutorial Home](home)