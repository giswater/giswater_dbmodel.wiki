## Description:
Defines data curves.
## Fields:

| Column name | Data type | Description | Domain values|
|:---:|:---:|:---:|:---:|
|id | character varying(16) | Id of curve| | |  
|curve_type | character varying(20) | Type of curve, defined on [inp_typevalue](https://github.com/Giswater/giswater_dbmodel/wiki/inp_typevalue) as _inp_value_curve_|`[STORAGE, SHAPE, DIVERSION, TIDAL, PUMP1, PUMP2, PUMP3, PUMP4, RATING, CONTROL]` | | 
|descript | text | Description| | |   
|expl_id| integer | Indicates which exploitation it is assigned to| | |
|log| text|Output information | | |   