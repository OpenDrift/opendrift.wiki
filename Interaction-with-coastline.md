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