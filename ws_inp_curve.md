## Description:
Defines data curves.
## Fields:

| Column name | Data type | Description | Domain values|
|:---:|:---:|:---:|:---:|
|id | character varying(16) | Id of curve| | |  
|curve_type | character varying(20) | Curve type, defined on [inp_typevalue](https://github.com/Giswater/giswater_dbmodel/wiki/inp_typevalue) as _inp_value_curve_|`EFFICIENCY, HEADLOSS, PUMP, VOLUME` | |  
|descript | text | Description| | |   
|sector_id|integer|Id of hydrological sector related to the rule||
|log|text|||