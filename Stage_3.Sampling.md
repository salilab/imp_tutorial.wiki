## RNA Polymerase II Example

### Step 3 - Sampling

With the system representation built and data restraints entered, the system is now ready to sample configurations.  We set up a replica exchange object, _mc1_:

```python
mc1=IMP.pmi.macros.ReplicaExchange0(m,
                                    representation,
                                    monte_carlo_sample_objects=sampleobjects,
                                    output_objects=outputobjects,
                                    crosslink_restraints=[xl1,xl2],
                                    monte_carlo_temperature=1.0,
                                    simulated_annealing=True,
                                    simulated_annealing_minimum_temperature=1.0,
                                    simulated_annealing_maximum_temperature=2.5,
                                    simulated_annealing_minimum_temperature_nframes=200,
                                    simulated_annealing_maximum_temperature_nframes=20,
                                    replica_exchange_minimum_temperature=1.0,
                                    replica_exchange_maximum_temperature=2.5,
                                    number_of_best_scoring_models=100,
                                    monte_carlo_steps=num_mc_steps,
                                    number_of_frames=num_frames,
                                    do_clean_first=True,
                                    global_output_directory="output")
```
Input Parameters are:
* The IMP model, _m_
* The system representation, _representation_
* _sampleobjects_ contains a list of structural components (generally _representation_) and restraints with ambiguous parameters which will be sampled
* _outputobjects_ contains a list of structural objects and restraints that will be included in output.
* Temperature parameters **Would these need to change based on system setup?  Do we just guess temperatures?**


To begin sampling:

```python
mc1.execute_macro()
```
---

### Sampling Output

Sampling will output the following files/folders

---

Analysis of the sampled models is described in [Stage 4: Analysis](Stage_4.Analysis)

---
[RNA Poly II Home](rnapolii)  
[Tutorial Home](home)
