OpenDrift contains a few specific models for several applications such as oil drift, search and rescue and fish eggs.


Model | Move with currents | Wind drift | Stokes drift  |  Vertical motion | Other processes  | Comment
--- | --- | --- | --- | --- | --- | --- |
**OceanDrift** | yes | yes (optional wind_drift_factor) | no | no | none | Basic model for e.g. drifters|
**OpenOil** | yes | yes (optional wind_drift_factor) | no | no | oil weathering | 2D oil model|
**OpenOil3D** | yes | yes (optional wind_drift_factor) | yes | wave entrainment, turbulence, buoyancy| Oil weathering | 3D oil model|
**Leeway** | yes | yes, at an angle. category-based empirical empirical wind_drift_factor | no (included in wind drift) | no | jibing (shifting orientation) 4% probability | Search and rescue |
**PelagicEgg** | yes | no | yes | turbulence, buoyancy | Biological behaviour | Fish eggs |