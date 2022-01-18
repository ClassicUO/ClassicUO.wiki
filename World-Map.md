There is a new World Map implemented in ClassicUO to replace the standard Radar map along with the use of 3rd party mapping tools.  To access the World Map use the button on the hotbar to open the gump. 

![](https://i.postimg.cc/KvJLVcSp/worldmap-bar.png)

![](https://i.postimg.cc/6pqRNsBW/worldmap.png)

## New World Map Features
* Resizable
* Zoom-able
* Shows Party Members
* "Free View" - drag to see other ares of the map
* Add Markers and Labels - Currently supports UOAM and Ultima Mapper marker files, as well as CSV file(s).  Marker images can be .cur, .ico, .png, or .jpg

You can toggle most of these new features by right clicking the World Map.

![](https://i.postimg.cc/NFbyWDV2/worldmap-options.png)

## Adding markers to the world map.

If your server provides marker files they are quite easy to get working with ClassicUO.  
1. Navigate to the `/Data/Client` folder and paste your server's marker files (UOAM, UM, or CSV).  
2. Create a `MapIcons` folder, if one doesn't already exist, and place map **icon** files there.  
3. Reload ClassicUO and the map should load the files.  If your server doesn't provide the marker files, you can read [here](https://github.com/andreakarasho/ClassicUO/wiki/World-Map/_edit#creating-a-csv-file-for-markers) on how to create the files yourself.

### Marker Options 
When right clicking the map for the options menu, there will also be a sub-menu for Marker Options.  This menu can be used to reload marker files, toggle markers/icons on and off, or to show/hide specific marker files.

![](https://i.postimg.cc/LXVPkmHp/worldmap-markeropt.png)

### Creating a CSV file for markers
The CSV format for World Map markers is quite simple.  The format is

`x,y,mapindex,name of marker,iconname,color,zoom level`

For example:

`1025,2702,0,Public Moongate,MOONGATEX,yellow,5`

Would put a marker labeled `Public Moongate` with yellow text and a moongate image, at the location of 1025x2702 on the Felucca map.  This icon will show up between zoom levels 5-9, and become a small dot on any zoom level below 5.

![](https://i.postimg.cc/vmVLnRgY/worldmap-pubgate.png)

## "Zones" feature
The World Map can now show "zones" (outlined areas). This is especially useful for showing guard zones in cities, but it can also be used for other area boundaries that don't normally change during the course of play.

To select which sets of zones are shown on your World Map, right-click on the World Map to show the context menu, and look for `Map Zone Options`. In that sub-menu you will see an entry called `Reload Map Zones` and an additional entry for each set of zones on your system.

If you don't have any such files on your system, you will simply see `<none>`.

You may have sets of zones in files provided specifically by your shard's launcher maintainer. These are files with names ending in `.zones.json` located in the `ClassicUO\Data\Client` subdirectory. These files describe shapes to be drawn on your map appropriate to the facet your character is standing in on the shard you play on.

The entry labeled `Reload Map Zones` will re-scan your system for `.zones.json` files in case you acquire such files and want to add them while ClassicUO is running.

For shard launcher maintainers and the technically inclined, there is a  [tool available for creating these files](https://github.com/rsuperior/guardlines-to-polygons) with some documentation.

![](https://user-images.githubusercontent.com/97489744/149636011-320ba519-4ec3-4a4a-956b-c3b444b3fda8.gif)