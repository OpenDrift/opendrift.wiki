### Increasing performance

OpenDrift is fairly optimised Python code, but simulations may take long time (even several days) if many elements (~millions) and many time steps (~thousands).
We hope to parallelise OpenDrift in the near future, to improve performance on machines with many cores. In the meantime, the following can be done to increase performance or decrease memory and disk usage:

* Decrease the number of particles to a minimum
* Use as large time steps as possible. When calling method run(), one can specify '```time_step```' which is the internal time step for calculation, and ```'time_step_output'``` which is the steps at which data are stored in memory (and written to file if ```outfile``` is specified)
* Reduce memory consumption by either:
  * specifying ```'export_buffer_length'``` in run(). 100 is default, but a smaller value may be specified if there are very many elements (~millions)
  * limit the number of variables saved to disk (and stored in memory) by providing a list of needed variables as the list ```'export_variables'``` when calling run()
* Interpolating reader data from 2D/3D blocks to the element positions can take considerable time if elements are spread over a large geographial region. For a given reader, the interpolation can be specified as ```<reader>.interpolation='nearest'``` (which is default) for a very fast nearest neighbour interpolation. The drawback is that there is no interpolation towards coast or islands. Specifying ```<reader>.interpolation='linearND'``` solves this issue, but takes considerably longer time.
* For the 3D models, vertical mixing takes considerable time. If not needed, this can be switched off by setting  ```o.config['processes']['turbulentmixing'] = False```
  * The mixing can also be significantly speeded up by using constant TS-profiles during the iterations, by specifying ```o.config['turbulentmixing']['TSprofiles'] = False```
  * The mixing may also be speeded up by setting a larger vertical resolution, which further allows for a larger time step (order dz^2).
    * mixing vertical resolution can be adjusted by ```o.config['turbulentmixing']['verticalresolution'] = 2 # meters```
    * mixing time step can be adjusted by ```o.config['turbulentmixing']['timestep'] = 100  # seconds```
    * The time step should be small enough to avoid debug-warnings like ```WARNING! some elements have p+q>1``` A vertical resolution of 2 m seems to allow for a time step of ~100 seconds.
* Quasi-parallelisation can be done by splitting the initial elements up in geographical sub-regions, and running simulations in parallel for each subset.
