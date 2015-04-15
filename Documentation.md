# Libraries
If PHP MapScript is not available/enabled, MapFile Generator uses an internal library to read and write .map MapFiles.

Documentation:
* **PHP MapScript** : go to <http://www.mapserver.org/mapscript/php/phpmapscript.html>
* **Internal library** : go to <http://jbelien.github.io/MapFile-Generator/library/> (generated with phpDocumentor)

# Application
This application is divided in 3 tabs : Editor, MapFile, and Map.

## Editor
This is the main part of the application. The **Editor** allows you to edit (or write) a MapFile.

## MapFile
You can view (in text form) the MapFile in this interface.   
3 functions (buttons) are available :
* **Open** : You can open a MapFile which is in the directory defined in the [*setting.ini* file](../Configuration) ;
* **Save** : You can save the MapFile on the server if the MapFile has previously be opened via **Open** function (button). It will overwrite the original MapFile ;
* **Export** : You can export the MapFile to your local disk ;

## Map
You can view the map, the scalebar, and the legend based on the current MapFile. If *MapServer* can't generate the images (if there is an error in the MapFile, for example), the message "Unable to draw the map/scalebar/legend." will be shown.
