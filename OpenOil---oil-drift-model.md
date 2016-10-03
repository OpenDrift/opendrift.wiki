OpenOil is an oil drift module bundled within the OpenDrift framework. There is both a [2D-version](https://github.com/knutfrode/opendrift/blob/master/opendrift/models/openoil.py), and [3D-version](https://github.com/knutfrode/opendrift/blob/master/opendrift/models/openoil3D.py) which adds turbulent vertical mixing. 

The oil weathering calculations is based on the [NOAA-ERR-ERD OilLibrary](https://github.com/NOAA-ORR-ERD/OilLibrary) package, which must be installed as a dependency.

Below is output from running [this example](https://github.com/knutfrode/opendrift/blob/master/examples/example_openoil3d.py)

![Drift](https://dl.dropboxusercontent.com/u/15885758/opendrift/OpenOil/openoil3d_drift.png)

![Oil budget](https://dl.dropboxusercontent.com/u/15885758/opendrift/OpenOil/openoil3d_oil_budget.png)
The oil budget consists of the following categories:
- evaporated: the sum of variable ```mass_evaporated``` for all elements
- surface: the sum of variable ```mass_oil``` for all elements not stranded where z = 0
- submerged: the sum of variable ```mass_oil``` for all elements not stranded where z < 0
- stranded: the sum of variable ```mass_oil``` for all elements which are stranded

![Average water content](https://dl.dropboxusercontent.com/u/15885758/opendrift/OpenOil/openoil3d_water_fraction.png)

[NetCDF output](https://dl.dropboxusercontent.com/u/15885758/opendrift/OpenOil/openoil3d.nc) from this example.