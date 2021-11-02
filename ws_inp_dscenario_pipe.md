## Description:
Defines pipe links properties in the selected consumption demand alternative.

## Fields:

| Column name | Data type | Description | Example |
|:---:|:---:|:---:|:---:|
|dscenario_id| integer |Id of demand scenario, defined on [cat_dscenario](https://github.com/Giswater/giswater_dbmodel/wiki/cat_dscenario)| |     
|arc_id | character varying(16) |Id of arc | | |     
|minorloss | numeric(12,6) | Lower loss coefficient associated with curves, direction changes, etc.| | |     
|status | character varying(12) |Status of pipe, defined on [inp_typevalue](https://github.com/Giswater/giswater_dbmodel/wiki/inp_typevalue) as _inp_value_status_pipe_ | `OPEN`|`CLOSED, CV, OPEN` |   
|roughness | numeric(12,4) |Pipe roughness | | |   
|dint | numeric(12,3) |Pipe diameter | | | 