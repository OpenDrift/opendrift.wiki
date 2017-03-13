### Improving performance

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
    * mixing time step can be adjusted by ```o.config['turbulentmixing']['timestep'] = 4  # seconds```
    * The time step should be small enough to avoid debug-warnings like ```WARNING! some elements have p+q>1``` A vertical resolution of 2 m seems to allow for a time step of ~4 seconds.
* Quasi-parallelisation can be done by splitting the initial elements up in geographical sub-regions, and running simulations in parallel for each subset.


### Some notes about performance

Each OpenDrift module has an attribute ```max_speed``` which indicates the maximum velocity that elements will likely encounter. This is accessible as ```o.max_speed``` for an OpenDrift object ```o```. Typical values are 2 m/s for ocean drift models, but as large as 12 m/s for the WindBlow module where elements move at the speed of the wind. It might be overriden by the user at any time, simply by writing ```o.max_speed = 3``` before starting a run. This parameter is not an absolute bound for instantaneous velocity, but rather for the average velocity in a particular direction over a time period. It serves two purposes:
 * If a reader providing landmask (```land_binary_mask```) has not been added to an OpenDrift object before a run i started, a Basemap landmask is created based on an estimated bound of where elements might propagate. This landmask is based on a bound around the positions at which elements have been seeded, with a buffer to east/west/north/south with a distance equal to ```o.max_speed * simulation_duration_seconds'. For good performance, it is of interest to keep this buffer as small as possible, as checking land encounter for many particles versus a large area of coastline and islands may be costly, in particular at full Basemap resolution.
 * During the run, all readers are called to return data (2D or 3D blocks) coevring all the elements. This block of data should not only cover elements at their present position, but also the area over which elements might move within the time of the next timestep of the reader (e.g. typically 1, 3, 6 or 24 hours for an ocean model). As with the landmask above, this buffer around present positions is calculated as ```o.max_speed * timestep_of_reader```. Again, it of interest to keep the buffer as small as possible to save time reading data from file (or from Thredds), but still avoiding that elements will exit the reader-block coverage within the timestep.
