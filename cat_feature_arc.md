---
## Description:
Catalog of arc type features with its specific characteristics.

## Fields:

| Column name | Data type | Description | Example | Domain values |
|:---:|:---:|:---:|:---:|:---:|
| id | character varying(30) | Feature id, defined on [cat_feature ](https://github.com/Giswater/giswater_dbmodel/wiki/cat_feature ) |`PIPE` ||
| type | character varying(30) | Feature name used by the system, non-customizable, defined on [sys_feature_cat](https://github.com/Giswater/giswater_dbmodel/wiki/sys_feature_cat) | `PIPE`||
| epa_default| character varying(30) | Feature type used by the model, non-customizable, defined on [sys_feature_epa_type](https://github.com/Giswater/giswater_dbmodel/wiki/sys_feature_epa_type)|`PIPE` |`[PIPE]`|