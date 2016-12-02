Documentation:
* http://osmnames.org/docs/
* http://osmnames.readthedocs.io/en/latest/
* Thesis Egloff 2016: https://eprints.hsr.ch/544/

Other sources:
* https://wiki.openstreetmap.org/wiki/Osmgeoref
* https://github.com/maddevsio/ariadna - Geocoder based on ElasticSearch with OSM importer (Go lang.)

Possible parser / search software:
* [libpostal](https://github.com/geometalab/OSMNames/wiki/libpostal-overview)
* Postgres FTS
* Addok http://addok-fr.readthedocs.io/fr/0.5.x-fr/
* ArcGIS Geocode Service, 
* And any search engine...

Notes about geonames:
* ...

Notes about building/postal addresses:
* See https://wiki.openstreetmap.org/wiki/Addresses (addr:housenumber ist mandatory, there's not only addr:street but also addr:place).
* Take addr:street just as foreign key to the street (name and other tags).
* addr:housenumber can contain "," to separate different house numbers for one building.
* ...