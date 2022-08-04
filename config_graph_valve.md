---
## Description:
Configuration of valve types used for graph processes.

## Fields:

| Column name | Data type | Description | Example | 
|:---:|:---:|:---:|:---:|
| id | character varying(50) | Name of valve type, defined as id in defined on [cat_feature_node](https://github.com/Giswater/giswater_dbmodel/wiki/cat_feature_node) where type is VALVE |`CHECK_VALVE` ||
| active| boolean |If true, valve is used in the process | `TRUE`| |