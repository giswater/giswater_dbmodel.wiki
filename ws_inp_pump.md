## Description:
Defines all pump contained in the network.

## Fields:

| Column name | Data type | Description | Domain values| 
|:---:|:---:|:---:|:---:|
|node_id | character varying(16) |Id of node | | |  
|power | character varying | Pump power| | |
|curve_id | character varying |Id of curve, defined on [inp_curve](https://github.com/Giswater/giswater_dbmodel/wiki/ws_inp_curve)  | | |     
|speed | numeric(12,6) |Pump speed | | |
|pattern | character varying |Id of pattern, defined on [inp_pattern](https://github.com/Giswater/giswater_dbmodel/wiki/ws_inp_pattern)  | | |   
|status | character varying(12) |Status of pump, defined on [inp_typevalue](https://github.com/Giswater/giswater_dbmodel/wiki/inp_typevalue) as _inp_value_status_pump_ | `CLOSED, OPEN` |   
|to_arc | character varying(16) |Id of arc that indicates flow direction| | |
|energyparam | character varying(30) | Parameter of energy, defined on [inp_typevalue](https://github.com/Giswater/giswater_dbmodel/wiki/inp_typevalue) as _inp_value_param_energy_|  `EFFIC, PATTERN, PRICE`|
|energyvalue | character varying(30) | Value of energy| | |
|pump_type | character varying(16) | Pump type, defined on [inp_typevalue](https://github.com/Giswater/giswater_dbmodel/wiki/inp_typevalue) as _inp_value_status_pump_  | `PRESSURE GROUP, PUMP STATION`|