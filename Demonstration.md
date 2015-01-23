The workflow of OpenDrift consists of the following steps:

### 1. import a **model** (physics, e.g. OD3D, Leeway, Ladim...)
```
from models.od3d import OD3D
o = OD3D()
```

The following minimalistic/idealised implementation of "OD3D" looks like this:
```
from openDriftSimulation import OpenDriftSimulation
from elements.oil import Oil

class OD3D(OpenDriftSimulation):

    ElementType = Oil
    required_variables = ['x_sea_water_velocity', 'y_sea_water_velocity']

    def update(self):
        # Simply move particles with ambient current
        self.update_positions(self.environment.x_sea_water_velocity,
                              self.environment.y_sea_water_velocity)

        # Evaporate 10% of oil mass
        evaporated = self.elements.massOil*0.1
        self.elements.massOil = self.elements.massOil - evaporated
        self.elements.massEvaporated = self.elements.massEvaporated + evaporated
```
This model uses particle type "Oil", which has specific properties.
This (any) "model" contains at least the function "update()" which uses environment data (provided by readers) to update positions/properties of particles (added by "seeder")
The "model" does not need to worry about map projections, vector orientations, how data are obtained, etc - it will focus on physics/chemistry only.

### 2. import and add **readers** which can provide the variables needed by the model (to update particle properties)

3. **seed** particles with given properties at desired positions (point, line, cone...)
4. add a **writer** for export of data to a desired format (not yet implemented)
5. Call "model.run()" to propagate particles until end of reader data:
  * use readers to retrieve environment data
  * update/propagate particles
  * deactivate stranded particles
