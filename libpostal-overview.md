# libpostal overview
check https://github.com/openvenues/libpostal

libpostal does 2 things

1. normalization of addresses
2. parsing of addresses

**Input:** address string like `Häringstrasse 2, Altstadt, 8001 Zurich, Switzerland`
## normalization
* language classification
* abbreviations extended, e.g. Str->Strasse, Rd->Road, W -> West
* numeric expression translated to numbers
* transliteration, e.g. cyrillic -> latin

## parsing
* separates address string into components like streetname and number, city, zip
* uses address templates from OpenCage https://github.com/OpenCageData/address-formatting, finds most appropriate template and parses accordingly

**Output:** structured address like `[('haeringstrasse', 'road'), ('2', 'house_number'), ('altstadt', 'suburb'), ('8001', 'postcode'), ('zurich', 'city'), ('switzerland', 'country')]`


* C library with several bindings e.g. for python https://github.com/openvenues/pypostal

Data that is considered for training the NLP:
* OSM: training examples of parsed addresses and language classifications
* geonames: for place names and postal code gazetter
* Quattroshapes/Zetashapes:  for administrative/local boundaries

## Appendix: OpenCage's address formatting
check: https://geocoder.opencagedata.com/

**Input:** structured address like
`house_number:  17`
 `road:          Rue du Médecin-Colonel Calbairac`
 `neighbourhood: Lafourguette`
 `suburb:        Toulouse Ouest`
 `postcode:      31000`
 `city:          Toulouse`
 `county:        Toulouse`
 `state:         Midi-Pyrénées`
 `country:       France`
 `country_code:  FR`

and

`Language Identifier, e.g. FR`

**Output:** address string as expected in this country

* address templates for almost all countries in the world
* perl processor implementing those templates https://metacpan.org/pod/Geo::Address::Formatter