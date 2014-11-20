## RNA Polymerase II Example:
---
### Stage 2 - Representation  
In this stage, the topology of the structural model is determined and the treatment of spatial restraints is set.  This is performed using the script _./modeling/modeling.py_


### Modeling Script

**Header**  
The header section defines the most common variables that the user would be interested in manipulating

```
#---------------------------
# Set up Input Files
#---------------------------
datadirectory = "../data/"
topology_file = datadirectory+"topology.txt"
target_gmm_file = datadirectory+'emd_1883.map.mrc.gmm.50.txt'
```
The first section defines where input files are located.  The [_topology_file_](topology_file) defines how the system components are structurally represented. _target_gmm_file_ stores the EM map data, which has already been converted into a Gaussian mixture model.


```
#--------------------------
# Set MC Sampling Parameters
#--------------------------
num_frames = 20000
num_mc_steps = 10
```
MC sampling parameters define the number of frames (model structures) which will be outputted during sampling. _num_mc_steps_ defines the number of Monte Carlo steps between outputted frames.  This setup would then encompass 200000 MC steps in total. 

```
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
_chain_of_super_rigid_bodies_ sets the connectivity of the rigid bodies? (/\/\/\ But this example has a list of two rigid bodies? /\/\/\)

---

Go line by line through rest of file?



**Modeling Script: Header** 


---

Completion of these steps sets the energy function.  The next step is [Stage 3: Sampling](Stage_3.Sampling)

---
[RNA Poly II Home](rnapolii)  
[Tutorial Home](home)