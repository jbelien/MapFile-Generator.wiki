# Class *Map*
## Constants
### Status
* STATUS_ON
* STATUS_OFF

### Units
* UNITS_INCHES
* UNITS_FEET   
* UNITS_MILES  
* UNITS_METERS 
* UNITS_KILOMETERS
* UNITS_DD     
* UNITS_PIXELS
* UNITS_NAUTICALMILES

## Properties
### Private
* string **fontsetfilename**
* string **symbolsetfilename**
* array **metadata**

### Public
* `array` **extent**
* int **height** (default: 500)
* string **name** (default: MYMAP)
* string **projection**
* int **status** (default: STATUS_ON)
* int **units** (default: UNITS_METERS)
* int **width** (default: 500)
* object **legend**
* object **scalebar**

## Methods