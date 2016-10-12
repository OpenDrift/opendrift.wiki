OpenOil is an oil drift module bundled within the OpenDrift framework. There is both a [2D-version](https://github.com/knutfrode/opendrift/blob/master/opendrift/models/openoil.py), and [3D-version](https://github.com/knutfrode/opendrift/blob/master/opendrift/models/openoil3D.py) which adds turbulent vertical mixing. 

The oil weathering calculations is based on the [NOAA-ERR-ERD OilLibrary](https://github.com/NOAA-ORR-ERD/OilLibrary) package, which must be installed as a dependency. The code for evaporation and emulsification in [OpenOil](https://github.com/knutfrode/opendrift/blob/master/opendrift/models/openoil.py) is borrowed from the [NOAA PyGnome](https://github.com/NOAA-ORR-ERD/PyGnome) code, and adapted to the OpenDrift architecture.

Below is output from running [this example](https://github.com/knutfrode/opendrift/blob/master/examples/example_openoil3d.py)

![Drift](https://dl.dropboxusercontent.com/u/15885758/opendrift/OpenOil/openoil3d_drift.png)

![Oil budget](https://dl.dropboxusercontent.com/u/15885758/opendrift/OpenOil/openoil3d_oil_budget.png)
The oil budget consists of the following categories:
- evaporated: the sum of variable ```mass_evaporated``` for all elements
- surface: the sum of variable ```mass_oil``` for all elements not stranded where z = 0
- submerged: the sum of variable ```mass_oil``` for all elements not stranded where z < 0
- stranded: the sum of variable ```mass_oil``` for all elements which are stranded

![Average water content fraction](https://dl.dropboxusercontent.com/u/15885758/opendrift/OpenOil/openoil3d_water_fraction.png)

Note that ```mass_oil``` is the mass of pure oil. The mass of oil emulsion (oil containing entrained water droplets) can be calculated as:
 - ```mass_emulsion = mass_oil / (1 - water_fraction)```

I.e. ```water_fraction = 0``` means pure oil, ```water_fraction = 0.5``` means mixture of 50% oil and 50% water, and ```water_fraction = 0.9``` (which is maximum) means 10% oil and 90% water.


[NetCDF output](https://dl.dropboxusercontent.com/u/15885758/opendrift/OpenOil/openoil3d.nc) from this example.