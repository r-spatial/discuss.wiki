R CRAN packages that need/use GDAL, GEOS, PROJ, and/or liblwgeom

* rgdal: GDAL, GEOS; ** 
* rgeos: GEOS
* sf: GDAL, GEOS, PROJ **
* lwgeom: GEOS, PROJ (liblwgeom is part of the package); depends on system files in `sf`
* gdalcubes: GDAL, PROJ
* sen2r: GDAL, PROJ, GEOS
* MODIStsp: GDAL, PROJ
* vapour: GDAL, PROJ
* terra: GDAL, GEOS, PROJ

** : sets GDAL_DATA and PROJ_LIB env variables in windows or OSX binaries, PROJ_LIB only for PROJ < 5 otherwise using `proj_context_set_search_paths()` C API.