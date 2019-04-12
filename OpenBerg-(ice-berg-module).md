OpenBerg is an iceberg drift module bundled within the OpenDrift framework. It is a 2D- driftmodel, but utilizes 3D current data.
The latest verion of the module is an improved version of a model initially created by Ron Saper at the Carleton University as a part of a larger project funded by the MITACS Organization.

Below is output from running [this example](https://github.com/OpenDrift/opendrift/blob/master/examples/example_openberg_det.py)

![Drift](https://drive.google.com/uc?id=1zFI70VClzKKWUyF6KaD8NAh3myzcEqCN)

Icebergs are advected at a constant fraction of the wind velocity. Default setting is 1.8%, but this fraction can be altered by entering this value as input when seeding objects.
The module accounts for Iceberg geometry by creating a compostite iceberg using the method described by Barker et. al. (2004), where the geometry is described as a function of the waterline length and thekeel depth of the iceberg. Those parameters are also taken as input values when seeding objects, with default setting: waterline length = 90.5m and keel depth = 60m.  
The composite iceberg is used to calculate weighted average of the current velocity across the iceberg keel.

The default settings may be explicitly be altered during seeding, e.g.:
```
o.seed_elements(4, 62,time=datetime.now(),water_line_length=100,keel_depth=90,wind_drift_factor=0.02)
```