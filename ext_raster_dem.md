---
## Description:
Catalog of raster.

## Fields:

| Column name | Data type | Description |
|:---:|:---:|:---:| 
|id| integer| Id | |
|rast | raster | Raster data | |
|rastercat_id | character varying(16) |Raster type, defined on [ext_cat_raster](https://github.com/Giswater/giswater_dbmodel/wiki/ext_cat_raster) | |
|envelope | geometry (Polygon,SRID)| Polygon field, with a grid, that allows subdivision and faster performance of a raster| |
