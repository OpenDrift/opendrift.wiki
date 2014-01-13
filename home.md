Design of an open and generic ocean drift model, working title: openDrift

The idea is to design and implement a generic, open source trajectory model for any kind of particles (Lagrangian Elements) drifting in the ocean.

Some planned, key features (to be discussed) are:

* Modularity:
  * Can read input (driver) data (wind, waves etc) from any source/model in any projection and file format (including Thredds)
    * reads only data for the relevant locations/times (where the active drifting objects are located)
    * should be easy to add “readers” for new sources/models
    * parameters referred to by their CF standard-names, for consistency
  * A core module will contain everything common to all types of particles (seeding, check crossing of coastline, fetch driver data, etc)
  * Separate modules with functions to advect and update the properties of various types of Lagrangian Elements:
    * oil (based on OD3D)
    * rigid objects (based on Leeway)
    * plankton, fish eggs, larvae
