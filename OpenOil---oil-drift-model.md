OpenOil is an oil drift module bundled within the OpenDrift framework. There is both a [2D-version](https://github.com/knutfrode/opendrift/blob/master/opendrift/models/openoil.py), and [3D-version](https://github.com/knutfrode/opendrift/blob/master/opendrift/models/openoil3D.py) which adds turbulent vertical mixing. 

The oil weathering calculations is based on the [NOAA-ERR-ERD OilLibrary](https://github.com/NOAA-ORR-ERD/OilLibrary) package, which must be installed as a dependency. The code for evaporation and emulsification in [OpenOil](https://github.com/knutfrode/opendrift/blob/master/opendrift/models/openoil.py) is borrowed from the [NOAA PyGnome](https://github.com/NOAA-ORR-ERD/PyGnome) code, and adapted to the OpenDrift architecture.

Below is output from running [this example](https://github.com/knutfrode/opendrift/blob/master/examples/example_openoil3d.py)

![Drift](https://dl.dropboxusercontent.com/u/15885758/opendrift/OpenOil/openoil3d_drift.png)
![Drift](https://www.dropbox.com/s/vcxi83x51c7ho05/openoil3d_oil_budget.png?dl=0)

![Oil budget](https://dl.dropboxusercontent.com/u/15885758/opendrift/OpenOil/openoil3d_oil_budget.png)

The oil budget consists of the following categories:
- evaporated: the sum of variable ```mass_evaporated``` for all elements
- surface: the sum of variable ```mass_oil``` for all active elements where z = 0
- submerged: the sum of variable ```mass_oil``` for all active elements where z < 0
- disperged: the sum of variable ```mass_oil``` for all elements which are disperged
- stranded: the sum of variable ```mass_oil``` for all elements which are stranded

The sum (total mass) shall equal the mass released. Note that the mass of oil is conserved, whereas the volume may change with changes in density and water uptake (emulsification). Therefore mass should be used for budgets, eventually converted to volume (by dividing on density) in the final step before presentation.

![Average water content fraction](https://dl.dropboxusercontent.com/u/15885758/opendrift/OpenOil/openoil3d_water_fraction.png)

Note that ```mass_oil``` is the mass of pure oil. The mass of oil emulsion (oil containing entrained water droplets) can be calculated as:
 - ```mass_emulsion = mass_oil / (1 - water_fraction)```

I.e. ```water_fraction = 0``` means pure oil, ```water_fraction = 0.5``` means mixture of 50% oil and 50% water, and ```water_fraction = 0.9``` (which is maximum) means 10% oil and 90% water.


[NetCDF output](https://dl.dropboxusercontent.com/u/15885758/opendrift/OpenOil/openoil3d.nc) from this example.

# Oil properties affecting the drift

The vertical (and thus indirectly also the horisontal) motion of oil (droplets) is affected by oil density and droplet diameters.

When using the NOAA oil weathering model (```o = OpenOil3D(weathering_model='noaa')```), the density is obtained from the NOAA database according to the oiltype selected when seeding. This value can not be overridden by the user, and it will also change during the simulation due to oil weathering processes (evaporation and emulsification). When using the default (primitive) weathering model (```o = OpenOil3D()```), the parameter ```'density'``` may be set when seeding (default is 880 kg/m3).

The droplet diameter may be given explicitly when seeding, e.g.:
```
o.seed_elements(4, 60, number=100, time=datetime.now(), diameter=1e-5)
```
In this case, the diameter will not change during the simulation, which is useful e.g. for sensitivity tests. The same diameter will be used for all elements for this example, but an array of the same length as the number of elements may also be provided.

If a constant droplet diameter is not given by the user, it will be chosen randomly within given config limits for a subsea spill ('blowout'), and modified after any later wave breaking event. Oil droplets seeded under sea surface (z<0) will be assigned initial diameters between the following limits, typical for a subsea blowout (Johansen, 2000):
```
o.config['input']['spill']['droplet_diameter_min_subsea'] = 0.0005  # 0.5 mm
o.config['input']['spill']['droplet_diameter_max_subsea'] = 0.005   # 5 mm
```
After each wave breaking event, a new diameter will be chosen between configurable limits and exponent:
```
o.config['turbulentmixing']['droplet_diameter_min_wavebreaking'] = 1e-5
o.config['turbulentmixing']['droplet_diameter_max_wavebreaking'] = 1e-3
o.config['turbulentmixing']['droplet_size_exponent] = 0
```
In this case a logarithmic distribution is used, with N ~ diameter^s, where s is the droplet_size_exponent.
A droplet_size_exponent of 0 (default) gives uniform distribution. A value of -2.3 corresponds to the empirical number distribution as found by Delvigne and Sweeney, and 0.7 gives the corresponding volume distribution (number distribution multiplied by diameter**3, since volume is proportinal to diameter**3).

The droplet size limits could also have been calculated dynamically from oil viscosity, but this is not yet implemented.
The limits above should eventually be adjusted *before* the time of seeding.
