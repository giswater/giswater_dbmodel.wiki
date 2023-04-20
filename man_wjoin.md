---
## Description:
Inventory table, that stores id and specific data of features with system id **WJOIN**.

## Fields:

| Column name | Data type | Description | 
|:---:|:---:|:---:|
| connec_id | character varying(16) | Id of connec|
| top_floor | integer | Highest floor of subscribers| |
| cat_valve | character varying(30) | Valve related to element, defined on [cat_node](https://github.com/Giswater/giswater_dbmodel/wiki/cat_node)| |
| brand | text | Brand defined on [cat_brand](https://github.com/Giswater/giswater_dbmodel/wiki/cat_brand),used in case when brand is not specified on node catalog | |
|  model | text | Model defined on [cat_brand_model](https://github.com/Giswater/giswater_dbmodel/wiki/cat_brand_model), used in case when model is not specified on node catalog| |
| wjoin_type| text | Type of wjoin|