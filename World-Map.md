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

If your server provides marker files (ie Ultima Mapper, UOAM, or custom files) they are quite easy to get working with ClassicUO.  Navigate to the `/Data/Client` folder and paste your server's marker files (UOAM, UM, or CSV).  Create a `MapIcons` folder, if one doesn't already exist, and place map icon files there.  Reload ClassicUO and the map should load the files.  If your server doesn't provide the marker files, you can read [here](https://github.com/andreakarasho/ClassicUO/wiki/World-Map/_edit#creating-a-csv-file-for-markers) on how to create the files yourself.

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