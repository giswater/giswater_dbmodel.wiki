---
## Description:
Configuration of relation between visit class and event parameters related to the class.
## Fields:

| Column name | Data type | Description | Example | 
|:---:|:---:|:---:|:---:|
| class_id | integer | Id of visit class, defined on [config_visit_class](https://github.com/Giswater/giswater_dbmodel/wiki/config_visit_class)|`1` ||
| parameter_id | character varying(50) |Id of parameter, defined on [config_visit_parameter](https://github.com/Giswater/giswater_dbmodel/wiki/config_visit_parameter) | `clean_arc`| |
| active | boolean | If true, relation is being used | `TRUE`||