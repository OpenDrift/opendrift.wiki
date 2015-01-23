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
Any "model" contains at least the function "update()" which updates positions/properties of particles (added by "seeder") using environmental data (provided by some "readers").
The "model" does not need to worry about map projections, vector orientations, how data are obtained, etc - it will focus on physics/chemistry only.

### 2. import and add **readers** which can provide the variables needed by the model (to update particle properties)
To add a reader for Norkyst800 data from a local file:
```
reader_norkyst = reader_netCDF_CF_generic.Reader('/opdata/roms/NorKyst-800m_ZDEPTHS_his_00.nc')
o.add_reader(reader_norkyst)
```
To add a reader for Arctic20 data from a Thredds server:
```
reader_arctic20 = reader_netCDF_CF_generic.Reader('http://thredds.met.no/thredds/dodsC/sea/arctic20km/1h/aggregate_be')
o.add_reader(reader_arctic20)
```

### 3. **seed** particles with given properties at desired positions (point, line, cone...)
```
time = datetime(2015,1,15,0,0,0) # Norkyst800
o.seed_point(lon=4.3, lat=60, radius=10000, number=3, massOil=5, time=None)
```

### 4. add a **writer** for export of data to a desired format (not yet implemented)

### 5. Call "model.run()" to propagate particles until end of reader data:
  * use readers to retrieve environment data
  * update/propagate particles
  * deactivate stranded particles
