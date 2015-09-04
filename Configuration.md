Create a `setting.ini` file in "MapFile Generator" root directory.

These are the parameters available :

* *mapserv* : url path to `mapserv`
* *fontset* : full path to MapServer fontset file
* *symbolset* : full path to MapServer symbolset file
* *font* : default fontname (label, legend, scalebar, ...)
* *directory* : full path to directory containing .map files
* *library* : full path to directory containing [MapFile PHP Library](https://github.com/jbelien/MapFile-PHP-Library) (optional)

Example :

    mapserv   = "/cgi-bin/mapserv"
    fontset   = "/usr/lib/cgi-bin/fonts.txt"
    symbolset = "/usr/lib/cgi-bin/symbols.txt"
    font      = "dejavusans"
    directory = "/var/www/mapserver-data"
    library   = "/var/www/library/mapfile-php-library"
