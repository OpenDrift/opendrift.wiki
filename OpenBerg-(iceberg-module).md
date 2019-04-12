OpenBerg is an iceberg drift module bundled within the OpenDrift framework. It is a 2D- driftmodel, but utilizes 3D current data.
The latest verion of the module is an improved version of a model initially created by Ron Saper at the Carleton University as a part of a larger project funded by the MITACS Organization.

Below is output from running [this example].(https://github.com/OpenDrift/opendrift/blob/master/examples/example_openberg_det.py)

![Drift](https://drive.google.com/uc?id=1VwcTmQLUnoQ-eBPYSs_QtuxpGjaXftJ5)

# Statistical modeling of current velocity
The reader ```reader_current_from_track.py``` is designed specifically for iceberg drift modeling. The reader uses observed positions and (if available) wind data to extrapolate the current velocity. The reader creates a uniform current field equal to the average residual speed (after subtracting wind component) of the iceberg between two observations. 

This reader allows for a statistical or partly statistical modeling of iceberg drift when used with the OpenBerg module.
An example script utilizing this reader can be found [here].(https://github.com/OpenDrift/opendrift/blob/master/examples/example_openberg_stat.py)

# Parameters and iceberg properties affecting drift
Icebergs are advected at a constant fraction of the wind velocity, default setting is ```wind_drift_factor = 0.018```.

The module accounts for Iceberg geometry by creating a compostite iceberg using the method described by Barker et. al. (2004), where the geometry is described as a function of the waterline length and the keel depth of the iceberg. Default setting: ```water_line_length = 90.5``` and ```keel_depth = 60```. 
The composite iceberg is used to calculate a weighted average of the current velocity across the iceberg keel.

The values of ```wind_drift_factor```, ```water_line_length``` and ```keel_depth``` may explicitly be altered during seeding, e.g.:
```
o.seed_elements(4, 62,time=datetime.now(),water_line_length=100,keel_depth=90,wind_drift_factor=0.02)
```