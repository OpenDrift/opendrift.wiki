The OpenDrift framework consists of the classes described below.
All classes can be replaced or subclassed, ensuring flexibility, modularity and reusability.

### Reader
A "Reader" is a class to read/retrieve input/driver data from a particular source. This can be a specific model (NorKyst800, Arome...) or source of observations (HF-radar, scatterometer...), with a specific file format/type, stored locally or retrieved through web protocols (e.g. OPeNDAP).
A Reader must contain the following:
* proj4 string declaring the spatial reference system ("projection") for which data can be returned
* minimum and maximum values of coordinates x and y (spatial bounds), as well as resolution (deltaX, deltaY)
* start and end times of the data availability (temporal bounds), as tell as timestep
* function read_parameters(parameters, time, positions, depths, block)
  * input:
    * parameters is a list of parameter names (following CF-convention) to be read
    * block is a boolean, meaning:
      * True: a 4D block is returned for each requested parameter, covering the requested x,y,depth,time space
      * False: parameters returned are valid for the exact requested positions. If requested positions/times are not exactly matching the spatial/temporal grid (defined by min/max/delta x,y,depth,time) of the Reader, nearest neighbour interpolation is used within the Reader.
  * output: time, x, y, depth for each parameter. 4D arrays if block=True, otherwise 1D arrays per parameter


A few Readers are contained within the core OpenDrift repository, but the main idea is that uses shall be able to easily make their own Readers for (local) models of interest. Therefore Readers class is defined to take care of only the very specific task of retrieving requested parameters for requested position and time. More complex tasks such as interpolation in time and space is taken care of centrally, preventing duplication of code.

### LagrangianElement
A "LagrangianElement" is the base class for any types of drifting elements. The base class has only position as its property (lon/lat/depth, or more generally: x/y/depth).
Subclasses of "LagrangianElement" will add more properties, such as density and viscosity for oil elements, and mass and size for 

### Model

### OpenDriftSimulation