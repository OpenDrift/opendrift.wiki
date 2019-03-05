![Image](https://github.com/knutfrode/opendrift/blob/master/docs/opendrift_logo.png)

OpenDrift is a software for modeling the trajectories and fate of objects or substances drifting in the ocean, or even in the atmosphere.

OpenDrift is open source, and is programmed in Python. As the software is very generic, it is rather a "framework" than a "trajectory model" in the traditional sense. Trajectory models for specific purposes (e.g. oil drift, search and rescue, larvae drift etc) may reuse all common functionality from the core model, and need only implement a Python Class describing the purpose-specific processes (physics/biology etc).
See [Requirements](Background-requirements) and [Data model](data-model) for more detailed information.

A [journal paper about OpenDrift](https://www.geosci-model-dev.net/11/1405/2018/) is published in Geoscientific Model Development. A [paper describing the technical details of the oil spill module OpenOil](https://www.ocean-sci.net/14/1581/2018/) is published in Ocean Science.

![OpenDrift animation](https://dl.dropboxusercontent.com/s/u9apyh7ci1mdowg/opendrift.gif?dl=0)

### Some key features:
* Open source, GPL v2 license, providing full transparency - no black boxes
* Very simple installation, core OpenDrift requires only Python standard libraries
* Platform independent, runs on Linux, Mac/OS X, Windows
* Python2 and Python3 compliant
* Fast - typical simulation time is ~30 seconds for a 66 hour simulation with 1000 particles
* Modular, may simulate transport and fate of any kind of of particles (oil, ships, persons, icebergs etc.)
  * Simple to make new modules, based on existing modules or blank template
* May use input forcing data (e.g. current, wind and waves) from any model, in any file format and any map projection
  * avoids need to preprocess driver data
  * map reprojection and vector rotation performed on-the-fly, using PyProj library
  * may use input forcing from remote datasets (e.g. Thredds)
* May use backup driver models (e.g. current, wind, waves) for robustness if first choice is not available
* May run backwards in time by simply specifying a negative time step
* Output saved to CF-compliant netCDF files (but export modules may be written for other formats).
* Basic [graphical user interface](https://github.com/OpenDrift/opendrift/wiki/Graphical-User-Interface) (presently supports only OpenOil and Leeway)
* Input from [ensemble models](https://github.com/OpenDrift/opendrift/blob/master/examples/example_ensemble.py)


### Disclaimer
OpenDrift is still in early development phase, and should be used with care for real studies and applications.

### Download and installation
The latest version of OpenDrift can be downloaded from [here](https://github.com/OpenDrift/opendrift/archive/master.zip) or with Git:

```git clone https://github.com/OpenDrift/opendrift.git```

The easiest and recommended way to install the dependencies is to use [Miniconda](http://conda.pydata.org/miniconda.html).
Note that the oil drift module (OpenOil) depends on [NOAA ADIOS OilLibrary](https://github.com/NOAA-ORR-ERD/OilLibrary), which is not yet compliant with Python3. Therefore Python2 (and Miniconda2) has to be used for oil drift simulations with OpenDrift.

The dependencies may then be installed with a single command:

```conda env create -f <env-file>```

with:

```<env-file>``` | Usage |
--- | --- |
conda_python3.yml | For Python3, without NOAA ADIOS oil library (see above) |
conda_python2_oil.yml | For Python2, including NOAA ADIOS oil library |
conda_python2_oil_netcdf141.yml | If the above does not work due to problem with HDF/netCDF4 |
conda_python2.yml | Python2 without NOAA ADIOS oil library |

After activating the installed environment, OpenDrift may be installed with the command:
```
python setup.py develop --user
```

The ```--user``` flag can be omitted if you want OpenDrift to be available for other users on the same machine.
By including the keyword ```develop``` it is not necessary to re-install OpenDrift after each update (```git pull```).

To be able to run the [commandline scripts](https://github.com/OpenDrift/opendrift/tree/master/opendrift/scripts), add the folder scrips to your PATH, e.g in .bashrc:

```export PATH=$PATH:$OPENDRIFT_FOLDER/opendrift/scripts/```


> Note that there is an [issue](https://github.com/ContinuumIO/anaconda-issues/issues/221) with some versions of GDAL in Conda, resulting in error ```TypeError: in method 'Geometry_Transform', argument 2 of type 'OSRCoordinateTransformationShadow'``` As a workaround, set the environment variable ```GDAL_DATA``` equal to the folder given by ```$gdal-config --datadir```

OpenDrift has been tested on various Linux, Mac and Windows operating systems.

#### Testing
To test that OpenDrift works as expected, run the script ```testall``` in the root folder. On Windows, tests can be run from dos prompt in the main opendrift-folder with the following command:
```
python -m unittest discover tests -p test_*.py
```
The last line of the output should report that all tests have been executed successfully.
 
For a demonstration of various capabilities, run some of the executable example scripts located in the subfolder [examples](https://github.com/OpenDrift/opendrift/tree/master/examples). Some of the scripts use sample netCDF files provided in the test_data folder, and others obtain data from online resources (Thredds).
If this works well, you may play with the model by editing the example scripts.

[Here is a detailed explanation of the steps involved when running the model](How-to-run-a-trajectory-simulation).

### License
OpenDrift is licensed under [GPL v2.0](https://www.gnu.org/licenses/gpl-2.0.txt) 

### Citation

If you have found OpenDrift useful for your study, please cite it as:

[```Dagestad, K.-F., Röhrs, J., Breivik, Ø., and Ådlandsvik, B.: OpenDrift v1.0: a generic framework for trajectory modelling, Geosci. Model Dev., 11, 1405-1420, https://doi.org/10.5194/gmd-11-1405-2018, 2018.```](https://www.geosci-model-dev.net/11/1405/2018/gmd-11-1405-2018.pdf)

For the oil spill module OpenOil, please cite in addition to above:

[```Röhrs, J., Dagestad, K.-F., Asbjørnsen, H., Nordam, T., Skancke, J., Jones, C. E., and Brekke, C.: The effect of vertical mixing on the horizontal drift of oil spills, Ocean Sci., 14, 1581-1601, https://doi.org/10.5194/os-14-1581-2018, 2018. ```](https://www.ocean-sci.net/14/1581/2018/)

### Contact

Please [create an issue](https://github.com/knutfrode/opendrift/issues) or contact knutfd@met.no for any questions.

[Click here](https://github.com/OpenDrift/opendrift/issues/32) if you want to receive emails about important changes or releases.