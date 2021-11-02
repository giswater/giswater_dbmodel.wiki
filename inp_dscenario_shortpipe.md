## Description:
Table of node features that inside model acts as arcs. The properties are set for the selected consumption demand alternative.


## Fields:

| Column name | Data type | Description | Domain values|
|:---:|:---:|:---:|:---:|
|dscenario_id| integer |Id of demand scenario, defined on [cat_dscenario](https://github.com/Giswater/giswater_dbmodel/wiki/cat_dscenario)| |     
|node_id | character varying(16) | Id of node| | |     
|minorloss | numeric(12,6) |Lower loss coefficient associated with curves, direction changes, etc. | | |      
|status | character varying(12) |Status of shortpipe, defined on [inp_typevalue](https://github.com/Giswater/giswater_dbmodel/wiki/inp_typevalue) as _inp_value_status_pipe_ |`CLOSED, CV, OPEN` | |   