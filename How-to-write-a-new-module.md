The main class of the OpenDrift framework is the **OpenDriftSimulation** class in the module [openDriftSimulation.py](https://github.com/knutfrode/opendrift/blob/master/models/opendrift.py), stored in the folder [models](https://github.com/knutfrode/opendrift/blob/master/models/).

A purpose specific trajectory model is made by subclassing "OpenDriftSimulation", mainly by:
* defining (or importing/reusing) a particle/element type (e.g. oil particle, larvae particle...) with its properties.
* defining which environment variables (wind, waves, current...) are needed by the model.
* defining a method "update" to be called at each model time step. This method will describe all physical/chemical process, and updates the properties of the elements, according to the environment variables.
  * Environment variables are obtained by [Readers](https://github.com/knutfrode/opendrift/wiki/Data-model); however, at time of writing a model/module one do not need to worry about how environment variables are obtained.

The best way to get started is to copy and modify an existing working model/module (e.g. [openoil](https://github.com/knutfrode/opendrift/blob/master/models/openoil.py)) or look at the [model_template](https://github.com/knutfrode/opendrift/blob/master/models/model_template.py) which contains instructions/comments.