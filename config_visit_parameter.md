---
## Description:
Table with basic parameter configuration.

## Fields:

| Column name | Data type | Description | Example | 
|:---:|:---:|:---:|:---:|
| id | character varying(50) | Id |`clean_arc` ||
| code | character varying(30) | Additional code of parameter| | |
| prameter_type | character varying(30) | Type of visit, defined on [om_typevalue](https://github.com/Giswater/giswater_dbmodel/wiki/om_typevalue) as _visit_param_type_  |`INSPECTION`||
| feature_type | character varying(30) |  Type of feature on which visit may be executed, defined on [sys_feature_type](https://github.com/Giswater/giswater_dbmodel/wiki/sys_feature_type)  | `ARC`||
| data_type | character varying(16) | Type of data that may be introduced | `TEXT`| |
| criticity | smallint |Parameter's importance level, defined on [om_typevalue](https://github.com/Giswater/giswater_dbmodel/wiki/om_typevalue) as _visit_parameter_criticity_  | `1 - Urgent`||
| descript | character varying(100) | Description | `Clean of arc`||
| form_type| character varying(30) | Type of form used for the parameter, defined on [om_typevalue](https://github.com/Giswater/giswater_dbmodel/wiki/om_typevalue) as _visit_form_type_| `event_standard`|| 
| vdefault | text | Parameter value inserted  by default | ||
| ismultifeature | boolean| If true, many feature types can be assigned to this event  | `FALSE`||
| short_descript | character varying(30) |Short description | `arc_cln_exec`| |
| active | boolean | If true, parameter is being used  | `TRUE`||