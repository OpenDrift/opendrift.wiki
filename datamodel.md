The classes described below are implemented.
All classes can be replaced (modularity) or subclassed (inheritance, for reusability).

### Reader
A "Reader" is a class to read/retrieve input/driver data from a particular source. The source can be a specific model (NorKyst800, Arome...) or source of observations (HF-radar, scatterometer...), with a specific file format/type, stored locally or retrieved through web protocols (e.g. OPeNDAP).
Any Reader must contain the following:
* proj4 string, declaring the spatial reference system ("projection") for which data can be returned
* minimum and maximum values of coordinates x and y (spatial bounds)
* start and end times of the data availability (temporal bounds)
* function read_parameters(parameters, time, positions, depths)
* function read_parameters_block(time, positions, parameters, depths)

### LagrangianElement
A "LagrangianElement" is the base class for any types of drifting elements. The base class has only position as its property (lon/lat/depth, or more generally: x/y/depth).
Subclasses of "LagrangianElement" will add more properties, such as density and viscosity for oil elements, and mass and size for 

### Model

### OpenDriftSimulation