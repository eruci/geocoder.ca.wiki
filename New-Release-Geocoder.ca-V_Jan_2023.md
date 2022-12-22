# Release Notes – Geocoder.ca V_Jan_2023
* Gist: Geocoder.ca API is now a mature codebase, hence most changes are internal enhancements. More data, faster performance and stability. 

# geocoder.ca API (development version)
* The autocomplete API will also return "PO Box" matches depending on the input.
* You can geocode points on interest as well as street addresses.
* You may use both 'geonumber` as well as `latitude`,`longitude` arguments for reverse geocoding.

# geocoder.ca API (production version)

## Internals
* Geocoder.ca now uses a customized implementation of the Hilbert Curve for geo indexing resulting in a 50% gain in performance.
* The latest version of street address data from statistics Canada road network file has been cleaned up and imported into the search index.
* The latest versions of the civic address databases from Canadian municipalities participating in the open data innitiative at open.canada.ca/en/open-data
* We've updated the city/neighborhood/locality lists for both USA and Canada
* Better address spelling correction and standardization
* More autocomplete coverage


## New Features
* Optionally you may request the nearest points of interest to be returned with your reverse geocoding search. More on the Places Search API
* 

## Breaking changes
* none

## Minor changes
* proper case formatting of city names and address names.

## Known Issues

* none