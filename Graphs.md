# Graph Overview
The King Phisher client utilizes [matplotlib](http://matplotlib.org/) when available to provide visual representation of campaign data in the form of various graphs. These graphs appear on the dashboard and can be created individually through the tools menu.

## Map Views
The King Phisher client supports showing the geographic location of client visits on map view. These maps are created with the [Matplotlib Basemap Toolkit](http://matplotlib.org/basemap/). Because of this, the basemap package is required in addition to matplotlib specifically for graphing data onto maps. Without basemap, the other graphs will still be available from matplotlib.