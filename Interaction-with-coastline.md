OpenDrift supports three different types of interaction with coastline/land:

To deactivate elements hitting the coastline (default for OpenOil):
```
>>> o.set_config('general:coastline_action', 'stranding')
```
![Animation](https://dl.dropboxusercontent.com/u/15885758/opendrift/stranding.gif)

To keep elements at coast until moved offshore at a later time (default for PelagicEgg):
```
>>> o.set_config('general:coastline_action', 'previous')
```
![Animation](https://dl.dropboxusercontent.com/u/15885758/opendrift/previous.gif)

For no interaction with coastline/land (default for WindBlow):
```
>>> o.set_config('general:coastline_action', 'none')
```

![Animation](https://dl.dropboxusercontent.com/u/15885758/opendrift/none.gif)


Note that if landmask and current are obtained from different readers (e.g. basemap and an ocean model), elements might get trapped at positions where the ocean model has a land pixel (i.e. zero current), if the corresponding point is offshore according to the landmask. For this case, the landmask should be taken from the same source as the current (e.g. a basemap reader should not be added manually). If elements are also moved by wind, this is not a problem, as wind is defined also over land.