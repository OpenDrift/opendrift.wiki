**The idea is to design and implement a generic, open source trajectory model for any kind of particles (Lagrangian Elements) drifting in the ocean.**

Working title: openDrift

NB: Text, code sample and figure below are all drafts, and not necessarily fully consistent.

Some planned/desired features (to be discussed) are:
* **Modular**
  * Can read input (driver) data (currents, wind, waves etc) from any source/model in any projection and file format (including Thredds)
    * reads data only for the relevant locations/times where the active drifting objects are located
    * should be easy to add “readers” for new sources/models
    * parameters referred to by their CF standard-names, for consistency
  * A **core module** will contain everything common to all types of particles
    * fetch driver data (wind, wave, current, water temp, air temp, diffusivity, etc)
    * check beaching
    * export output, with possibility to import for continued simulation
    * switch between "trajectory view" (history for each particle) and "field view" (particle positions/properties at given time)
    * plot figure (trajectories, or spatial distribution at given time; density maps, convex hull, ...)
  * **Separate modules** with functions to advect and update the properties of specific types of particles:
    * oil (based on OD3D)
    * rigid objects (based on Leeway)
    * plankton, fish eggs, larvae
  * Generic module for **seeding of particles** (point source, line, cone, shapefile, satellite image initialisation etc)
* **Robust**
  * using priority list of driver data in case a source is missing, or if the particles exits the coverage in space or time. Using climatology or constant values as last option.
  * gracious error handling (try-except)
* **Fast** (enough)
  * Using vectorized code (performance similar to c and fortran)
* **Flexible**
  * Can be run for at any location worldwide where driver data are available
  * Option to run both forwards and backwards in time
  * Modules and functions/parameterisations can be modified easy by the user, e.g. for sensitivity tests and scientific studies
* **Stochastic**
  * Take into account uncertainty:
    * ensemble input
    * multi-driver ensemble
    * error, standard deviation
  * Yet reproducible, using pseudo-random numbers, allowing sensitivity tests (various parameterisations, driver data sources etc)
* **Programmed in Python**
  * with optional possibility to implement specific modules og bottlenecks in other laguages, e.g. c or fortran
  * platform independent and easy (no) installation
    * based on as few (standard) packages as possible:
      * scipy for scientific functions
      * matplotlib for plotting functions
      * basemap for GSHHS coastline for plots and for checking if particles should be stranded ( Basemap.[is_land()](http://matplotlib.org/basemap/api/basemap_api.html#mpl_toolkits.basemap.Basemap.is_land) )
  * clean code, following the [PEP8](http://www.python.org/dev/peps/pep-0008/) style guide

***

### Data model

A draft UML diagram is given below

![datamodel](https://raw.github.com/knutfrode/opendrift/master/doc/opendrift_UML.png)

Explanation:

* "LagrangianElement" is the core class, containing the history (including present) values of longtiude, latitude, depth and time for each "particle"
  * Subclasses are made for specific types of particles (e.g. OilParticle), which adds specific properties and methods to the generic ones. 
* A generic class OpenDriftSimulation stores all information for a specific run, including a list of active lagrangian elements (added by a generic and independent Source class/method). Particles which are stranded, dead etc, are successively moved to a list of "deactivated elements"
  * An OpenDriftSimulation class also "has" a set (typically three) of "PointReaders" which are independent modules/classes with the specific task of providing driver data (currents, wind etc) for requested (particle) positions and times.
  * The OpenDriftSimulation class also has generic methods to advect particles as passive tracers. Subclasses for specific particle types may overload this with specific methods for calculation of advection vectors, and to update properties (e.g. weathering of oil, jibing of ships etc)

### Generic flowchart

![flowchart](https://raw.github.com/knutfrode/opendrift/master/doc/opendrift_flowchart.png)

It might be desirable with different timesteps for:
* advecting particles
* updating particle properties
* appending output to file

### Hypothetical usage
```
>>from openDrift import OilDriftSimulation
>>os = OilDriftSimulation(name='test_simulation')

>>os.set_source(lon=4, lat=60, start=datetime(2013,12,24,12,0,0), durationHours=10, rateKgPerHour=1000)

>>os.set_point_reader(['current', 'SST'], ['norkyst800', 'Nordic4km', 'climatology'])
>>os.set_point_reader('wind', ['arome2.5', 'Hirlam', 'ECMWF', 'end'])
>>os.set_point_reader('waves', ['WAM4km', 'WAMNordic', 0])

>>os.run_simulation(timeStepMinutes=15, logFile='log.txt', numHours=72)

>>os.export(outFile)
>>os.plot(figureName='oildrift.png')
```


***
See presentations from NOAA regarding GNOME/ADIOS models, with several similar ideas:

https://ceprofs.civil.tamu.edu/ssocolofsky/nfm/Downloads/Workshop_2012/Plenary_Gnome.ppt.pdf

http://www.youtube.com/watch?v=3pJlgQRn1jY