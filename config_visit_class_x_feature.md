---
## Description:
Configuration of relation between visit class and feature table on which visit insert will be possible.
## Fields:

| Column name | Data type | Description | Example | 
|:---:|:---:|:---:|:---:|
| tablename | character varying(30) | Name of feature table or view | `v_edit_arc`|| 
| visitclass_id | integer | Id of visit class, defined on [config_visit_class](https://github.com/Giswater/giswater_dbmodel/wiki/config_visit_class)| `1`| | 
| active | boolean | If true, relation is being used |`TRUE` ||