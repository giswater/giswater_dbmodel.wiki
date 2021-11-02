---
## Description:
The base map group consists of tables related to address and raster data.
Address data are used for searching the exact location on the map and, in case of water supply, it's also used to situate the source of the minimum cut process.
Raster data, apart from acting as a backgroud image, may be used to capture the elevation of the network elements.
<br>
Giswater allows two ways of storing base map data - inside a schema, which is recommended in case of having just one project, or by creating a common **'utils'** schema which shares data of addresses and rasters between both water supply and urban drainage projects. In this case the tables inside **utils** schema has the same names as those listed below, but without _'ext__' prefix and inside working schema appear new views with the prefix.

**Address related data**
* [ext_municipality](https://github.com/Giswater/giswater_dbmodel/wiki/ext_municipality)
* [ext_district](https://github.com/Giswater/giswater_dbmodel/wiki/ext_district)
* [ext_plot](https://github.com/Giswater/giswater_dbmodel/wiki/ext_plot)
* [ext_type_street](https://github.com/Giswater/giswater_dbmodel/wiki/ext_type_street)
* [ext_streetaxis](https://github.com/Giswater/giswater_dbmodel/wiki/ext_streetaxis)
* [ext_address](https://github.com/Giswater/giswater_dbmodel/wiki/ext_address)

**Raster data**
* [ext_cat_raster](https://github.com/Giswater/giswater_dbmodel/wiki/ext_cat_raster)
* [ext_raster_dem](https://github.com/Giswater/giswater_dbmodel/wiki/ext_raster_dem)