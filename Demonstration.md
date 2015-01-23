The workflow of OpenDrift consists of the following steps:

1. import a **model** (physics, e.g. OD3D, Leeway, Ladim...)
2. import and add **readers** which can provide the variables needed by the model (to update particle properties)
3. **seed** particles with given properties at desired positions (point, line, cone...)
4. add a **writer** for export of data to a desired format (not yet implemented)
5. Call "model.run()" to propagate particles until end of reader data:
  * use readers to retrieve environment data
  * update/propagate particles
  * deactivate stranded particles
