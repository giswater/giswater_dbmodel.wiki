---
## Description:
Table that stores information of mincut results related to hydrometers.

## Fields:
| Column name | Data type | Description | Example |
|:---:|:---:|:---:|:---:|
id | serial | Id | | | 
result_id | integer |Id of related mincut, defined on [om_mincut](https://github.com/Giswater/giswater_dbmodel/wiki/om_mincut) | | | 
hydrometer_id | character varying(16) | Id of hydrometers involved in the process  | | | 