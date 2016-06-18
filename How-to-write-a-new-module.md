The main class of the OpenDrift framework is the **OpenDriftSimulation** class in the module [openDriftSimulation.py](https://github.com/knutfrode/opendrift/blob/master/models/opendrift.py), stored in the folder [models](https://github.com/knutfrode/opendrift/blob/master/models/).

A purpose specific trajectory model is made by subclassing **OpenDriftSimulation** (or any of its subclasses/models), mainly by:
* defining (or importing/reusing) a particle/element type (e.g. oil particle, larvae particle...), by specifying names and default values of the (additional) properties the elements shall have.
* defining which environment variables (wind, waves, current...) shall be needed by the model to update positions and properties of elements (below).
  * these environment variables are obtained by [Readers](https://github.com/knutfrode/opendrift/wiki/Data-model); however, when writing a model/module one do not need to worry about how environment variables are obtained.
* defining a class method **update()** to be called at each model time step.

The method **update()** will in principle do three different things, regardless of the specific application:

### 1. Moving elements
### 2. Modifying element properties
### 3. Deactivating elements


***

The best way to get started is to copy and modify an existing working model/module (e.g. [openoil](https://github.com/knutfrode/opendrift/blob/master/models/openoil.py)) or look at the [model_template](https://github.com/knutfrode/opendrift/blob/master/models/model_template.py) which contains instructions/comments.