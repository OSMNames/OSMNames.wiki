Documentation:
* http://osmnames.org/docs/
* http://osmnames.readthedocs.io/en/latest/
* Thesis Egloff 2016: https://eprints.hsr.ch/544/

## Hierarchichal Geonames

Notes about (tag) list of toponyms in OSMNames (see [issue #48](https://github.com/OSMNames/OSMNames/issues/48) ):
* mountains, hills => "natural=peak" (point, area)
* water bodies
 * (reject covered=>yes, see https://github.com/openmaptiles/openmaptiles/blob/master/layers/water/mapping.yaml
 * landuse => reservoir
 * natural => water / bay
 * waterway => river / riverbank / stream / canal / drain / ditch
* island
* desert

## Building Addresses

### Notes about collecting building address info:
Missing:
* node with addr-tag and no addr:street
* ...

Wrong:
* addr-coordinate outside building 
* ...