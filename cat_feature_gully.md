---
## Description:
Catalog of gully type features with its specific characteristics.

## Fields:

| Column name | Data type | Description | Example | 
|:---:|:---:|:---:|:---:|
| id | character varying(30) | Feature id, defined on [cat_feature](https://github.com/Giswater/giswater_dbmodel/wiki/cat_feature)  | `GULLY`||
| type | character varying(30) | Feature name used by the system, non-customizable, defined on [sys_feature_cat ](https://github.com/Giswater/giswater_dbmodel/wiki/sys_feature_cat )  |`GULLY` ||
| double_geom | json |  Allows to control the double-geometry of gully elements. Double geometry is the possibility that an object has two geometries, in this case, node and polygon. | ||
| epa_default| character varying(30) | Feature type used by the model, non-customizable, defined on [sys_feature_epa_type](https://github.com/Giswater/giswater_dbmodel/wiki/sys_feature_epa_type) | `[PIPE]`||