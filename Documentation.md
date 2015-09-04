# Libraries
If PHP MapScript is not available/enabled, MapFile Generator uses an internal library to read and write .map MapFiles.

Documentation:
* **PHP MapScript** : go to <http://www.mapserver.org/mapscript/php/phpmapscript.html>
* **MapFile PHP Library** : go to <http://jbelien.github.io/MapFile-PHP-Library/docs/namespaces/MapFile.html> (generated with phpDocumentor)

# Application
If MapScript is available and enabled, this application uses MapScript and shows the MapServer version number (x.y.z) as an integer (x\*10000 + y\*100 + z) ; if not, you have to download [MapFile PHP Library](https://github.com/jbelien/MapFile-PHP-Library) and configure the application to read and write the MapFile.

This application is divided in 3 tabs : Editor, MapFile, and Map.
## Editor
This is the main part of the application. The **Editor** allows you to edit (or write) a MapFile.

The first part concerns the main parameters of the MapFile :
* Map name
* Map projection
* Map extent (will automaticaly be filled if you change the map projection)

The checkbox "Enable WMS" add the WMS functionnality to the MapFile and the Layers.

### Layers
First, enter a layer name and choose the layer type ; then, you can click on the cogs button to edit the other layer properties :
* **Data**
  * Projection (PROJECTION)
  * Connection type (CONNECTIONTYPE)
  * Connection (CONNECTION)
  * Data (DATA)
  * Filter item (FILTERITEM)
  * Filter (FILTER)
  * Group (GROUP)
* **Label & Style**
  * Display range (MINSCALEDENOM & MAXSCALEDENOM)
  * Opacity (OPACITY)
  * Class item (CLASSITEM)
  * Label item (LABELITEM)
  * Class
    * Name (NAME)
    * Expression (EXPRESSION)
    * Label
      * Align (ALIGN)
      * Position (POSITION)
      * Color (COLOR)
      * Outline color (OUTLINECOLOR)
      * Display range (MINSCALEDENOM & MAXSCALEDENOM)
    * Style
      * Color (COLOR)
      * Outline color (OUTLINECOLOR)
      * Width (WIDTH)
      * Symbol (SYMBOL)
      * Size (SIZE)
      * Pattern (PATTERN)

More info : <http://mapserver.org/mapfile/index.html>

## MapFile
You can view/edit (in text form) the MapFile in this interface.   
3 functions (buttons) are available :
* **Open** : You can open a MapFile which is in the directory defined in the [*setting.ini* file](../Configuration) ;
* **Edit** : You can make the MapFile editable in text form ;
* **Save** : You can save the MapFile on the server if the MapFile has previously be opened via **Open** function (button). It will create a .bak file and overwrite the original MapFile ;
* **Export** : You can export the MapFile to your local disk ;

## Map
You can view the map, the scalebar, and the legend based on the current MapFile. If *MapServer* can't generate the images (if there is an error in the MapFile, for example), the message "Unable to draw the map/scalebar/legend." will be shown.
There is a link to MapServer internal Viewer (OpenLayers).
