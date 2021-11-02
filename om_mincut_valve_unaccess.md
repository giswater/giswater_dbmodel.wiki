---
## Description:
Table that stores information about custom change of valve accessibility.

## Fields:

| Column name | Data type | Description | Example |
|:---:|:---:|:---:|:---:| 
id | serial | Id | | |  
result_id | integer |  Id of related mincut, defined on [om_mincut](https://github.com/Giswater/giswater_dbmodel/wiki/om_mincut)| | | 
node_id | character varying(16) | Id of valves set to unaccessible | | 