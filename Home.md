Documentation:
* http://osmnames.org/docs/
* http://osmnames.readthedocs.io/en/latest/
* Thesis Egloff 2016: https://eprints.hsr.ch/544/

## Hierarchichal Geonames

Notes about (tag) list of toponyms in OSMNames (see [issue #48](https://github.com/OSMNames/OSMNames/issues/48) ):
* mountains, hills => "natural=peak" (point, area)
    - Note (Simran): At the moment, there does not exist a tag for hills. However, a tag `peak=hill` has been proposed. Please see the [wiki](http://wiki.openstreetmap.org/wiki/Tag:natural%3Dpeak#Possible_Tagging_Mistakes) for the tag `natural=peak` and [proposed features](http://wiki.openstreetmap.org/wiki/Proposed_features/peak). On taginfo, we can see that there are 123 entries with the tag [peak=hill](https://taginfo.openstreetmap.org/tags/peak=hill) and 2809 entries for the tag [natural=hill](https://taginfo.openstreetmap.org/tags/natural=hill).
* water bodies
 * (reject covered=>yes, see https://github.com/openmaptiles/openmaptiles/blob/master/layers/water/mapping.yaml
 * landuse => reservoir
 * natural => water / bay
 * waterway => river / riverbank / stream / canal / drain / ditch
* island
* desert

Notes:
* Which ranking to relate to each object? See e.g. Nominatim https://wiki.openstreetmap.org/wiki/Nominatim/Development_overview, https://github.com/openstreetmap/Nominatim/blob/master/sql/functions.sql
* Which bbox to relate to each point object? no? default (=> open new issue about that?)

## Building Addresses

### Notes about collecting building address info:
Missing:
* node with addr-tag and no addr:street
* ...

Wrong:
* addr-coordinate outside building 
* ...