---
## Description:
Catalog of connec type features with its specific characteristics.

## Fields:

| Column name | Data type | Description | Example | 
|:---:|:---:|:---:|:---:|
| id | character varying(30) | Feature id, defined on [cat_feature](https://github.com/Giswater/giswater_dbmodel/wiki/cat_feature) | `FOUNTAIN`||
| double_geom | json | Allows to control the double-geometry of connec elements. Double geometry is the possibility that an object has two geometries, in this case, node and polygon | ||
| epa_default| character varying(30)| Defines by default the EPA type element | `JUNCTION`||