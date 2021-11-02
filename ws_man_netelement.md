---
## Description:
Inventory table, that stores id and specific data of features with system id **NETELEMENT**.

## Fields:

| Column name | Data type | Description | 
|:---:|:---:|:---:|
|node_id | character varying(16) | Id of node|
|serial_number | character varying(30) |Serial number of an element | |
|  brand | text | Brand defined on [cat_brand](https://github.com/Giswater/giswater_dbmodel/wiki/cat_brand),used in case when brand is not specified on node catalog | |
|  model | text | Model defined on [cat_brand_model](https://github.com/Giswater/giswater_dbmodel/wiki/cat_brand_model) ,used in case when model is not specified on node catalog| |