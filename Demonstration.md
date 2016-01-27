The best way to get familiar with OpenDrift is to run and examine/edit the example-scripts located in the root folder. Below is some explanation of the main steps:

### 1. import a **model** (physics, e.g. OpenOil, Leeway, Ladim...)
First make sure you are within the opendrift folder, or alternatively add this folder to your PYTHONPATH.
Then e.g. an instance of the OpenOil module may be imported and initialised by the commands:
```
from models.openoil import OpenOil
o = OpenOil()
```

The current implementation of the "OpenOil" module is shown [here](https://github.com/knutfrode/opendrift/blob/master/models/openoil.py).

This model uses particle type "Oil", which has specific properties.
Any "model" contains at least the function "update()" which updates positions/properties of particles (added by "seeder") using environmental data (provided by some "readers").
The "model" does not need to worry about map projections, vector orientations, how data are obtained, etc - it will focus on the physical/chemical processes only.

### 2. import and add **readers** which can provide the variables needed by the model (to update particle properties)
To generate a reader for Norkyst800 data from a local file:
```
reader_norkyst = reader_netCDF_CF_generic.Reader('/opdata/roms/NorKyst-800m_ZDEPTHS_his_00.nc')
```
To generate a reader for Arctic20 data from a Thredds server:
```
reader_arctic20 = reader_netCDF_CF_generic.Reader('http://thredds.met.no/thredds/dodsC/sea/arctic20km/1h/aggregate_be')
```

The reader can be "inspected" with "print reader_arctic20":
```
===========================
Reader: arctic20_thredds
Projection: 
  +proj=stere +a=6371000 +b=6371000 +lat_0=90 +lat_ts=60 +lon_0=58
Coverage: 
  xmin: -4171000.000000   xmax: 2209000.000000   step: 20000.000000
  ymin: -2557000.000000   ymax: 2223000.000000   step: 20000.000000
  Corners (lon, lat):
    (-60.06,  46.64)  (-166.82,  60.46)
    ( -0.49,  45.26)  ( 98.82,  58.27)
Depths [m]: 
  [ 0.  3.]
Available time range:
  start: 2015-01-20 12:30:00   end: 2015-01-31 11:30:00   step: 1:00:00
Variables:
  sea_surface_elevation
  sea_ice_area_fraction
  y_sea_water_velocity
  sea_water_potential_temperature
  area_type
  sea_floor_depth_below_sea_level
  sea_water_salinity
  x_sea_water_velocity
  sea_ice_thickness
===========================

```
The suitability of a netCDF-file or a Thredds URL may also be tested from the commandline:

```$ ./scripts/readerinfo.py <filename/URL>```

It is necessary to add readers for all the variables required by the specific module. Most modules will need a landmask, for detecting stranding towards a coastline.  A landmask may e.g. be taken from the Python Basemap library (GSHHS coastline):
```
reader_basemap = reader_basemap_landmask.Reader(
                    llcrnrlon=2, llcrnrlat=59,
                    urcrnrlon=8, urcrnrlat=63,
                    resolution='h', projection='merc')
```
The readers can then be added to the module object, where the order will decide if several readers provide the same variable:
```
o.add_reader([reader_basemap, reader_norkyst, reader_arctic20])
```

### 3. **seed** particles with given properties at desired positions (point, line, cone, contour from satellite image...)
```
time = datetime(2015,4,3,6,0,0)
o.seed_elements(lon=4.3, lat=60, radius=1000, number=1000, time=time)
```

Run the script [example_seed_demonstration.py](https://github.com/knutfrode/opendrift/blob/master/example_seed_demonstration.py) for a demonstration of various ways to seed elements.

### 4. Call "o.run()" to start the model run:
The following tasks are performed iteratively with a given time step:
  * use readers to retrieve environment data
  * update/propagate particles
  * deactivate stranded particles

After the "run", status can be inspected:
```
===========================
Model:	OpenOil
	83 active Oil particles  (17 deactivated)
Projection: +proj=stere +lat_0=90 +lon_0=70 +lat_ts=60 +units=m +a=6.371e+06 +e=0 +no_defs
-------------------
Environment variables:
  -----
  x_sea_water_velocity
  y_sea_water_velocity
     1) http://thredds.met.no/thredds/dodsC/sea/norkyst800m/1h/aggregate_be
  -----
  x_wind
  y_wind
     1) http://thredds.met.no/thredds/dodsC/arome25/arome_metcoop_default2_5km_latest.nc
  -----
  land_binary_mask
     1) basemap_landmask
Time:
	Start: 2015-03-04 06:00:00
	Present: 2015-03-12 14:00:00
	Iterations: 200
Time spent:
	Fetching environment data: 0:00:15.250431 
	Updating elements: 0:00:00.268629 
===========================

```
A figure is plotted with the command "o.plot()"

![](https://dl.dropboxusercontent.com/u/15885758/opendrift_sample_plot.png)
Green stars mark initial (seeding) positions, red stars are stranded elements, and blue elements are still active at end of simulation.

Typing "o.animation()" will show an animation of the last run.
See the Gallery-items in the menu at the top right of this page for some example of output figures and animations.

The output is saved (if desired) to a file. An example output file is available [here](https://dl.dropboxusercontent.com/u/15885758/openoil.nc), following the 
[netCDF CF conventions on trajectory data](http://cfconventions.org/Data/cf-conventions/cf-conventions-1.6/build/cf-conventions.html#idp8377728).