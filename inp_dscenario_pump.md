## Description:
Defines pumps properties in the selected consumption demand alternative.

## Fields:

| Column name | Data type | Description | Domain values| 
|:---:|:---:|:---:|:---:|
|dscenario_id| integer |Id of demand scenario, defined on [cat_dscenario](https://github.com/Giswater/giswater_dbmodel/wiki/cat_dscenario)| |  
|node_id | character varying(16) |Id of node | | |  
|power | character varying | Pump power| | |
|curve_id | character varying |Id of curve, defined on [inp_curve](https://github.com/Giswater/giswater_dbmodel/wiki/ws_inp_curve)  | | |     
|speed | numeric(12,6) |Pump speed | | |
|pattern | character varying |Id of pattern, defined on [inp_pattern](https://github.com/Giswater/giswater_dbmodel/wiki/ws_inp_pattern)  | | |   
|status | character varying(12) |Status of pump, defined on [inp_typevalue](https://github.com/Giswater/giswater_dbmodel/wiki/inp_typevalue) as _inp_value_status_pump_ | `CLOSED, OPEN` | 