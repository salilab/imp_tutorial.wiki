## RNA Polymerase II Example

### Step 3 - Sampling

With the system representation built and data restraints entered, the system is now ready to sample configurations.  A replica exchange run can be set up using the macro _ReplicaExchange0_:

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
                                    global_output_directory="output")
```
Input parameters and [defaults] are:
* **_m_**: The IMP model
* **_representation_**: The system [representation](Stage_2.Representation)
* **_sampleobjects_**: a list of structural components (generally _representation_) that will be moved and restraints with parameters that need to be sampled
* **_outputobjects_**: a list of structural objects and restraints that will be included in output
* **_crosslink_restraints_**: List of cross-link restraints to be included in the RMF file for visualization
* **_monte_carlo_temperature_**: This temperature may need to be optimized based on post-sampling analysis [1.0]
* **_simulated_annealing_**: Flag to either do or not do annealing.  [True]
* **_simulated_annealing_minimum_temperature_**: Should be same as _monte_carlo_temperature_ [1.0]
* **_simulated_annealing_maximum_temperature_**: [2.5]
* **_simulated_annealing_minimum_temperature_frames_**: Number of frames to compute at minimum temperature [200]
* **_simulated_annealing_maximum_temperature_frames_**: Number of frames to compute at temps >_simulated_annealing_maximum_temperature_  [20]
* **_replica_exchange_minimum_temperature_**: Should be same as _monte_carlo_temperature_ [1.0]
* **_replica_exchange_maximum_temperature_**: High temperature for Replica Exchange [2.5]
* **_monte_carlo_steps_**: Total number of MC steps between output frames [10]
* **_number_of_frames_**: Number of frames to output [1000]
* **_number_of_best_scoring_models_**: number of top-scoring PDBs to keep around for analysis [500]
* **_global_output_directory_**: Folder that will be created to house output. [./output]


---
The sampling is performed by executing the macro built above:

```python
mc1.execute_macro()
```
---

If you want to run this script yourself, simply change into the `rnapolii/modeling` directory and then run the script with Python:

```
python modeling.py
```

It will take a very long time to complete the sampling; to get an idea of what's going on you can run it with only 50 output frames by adding the `--test` option:

```
python modeling.py --test
```

### Sampling Output

Sampling will output the following files/folders

---

Analysis of the sampled models is described in [[Stage 4: Analysis|Stage 4: Analysis Part 1]]

---
[RNA Poly II Home](rnapolii_home)  
[Tutorial Home](home)
