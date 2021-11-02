## Description:
Table of node features that inside model acts as arcs.

## Fields:

| Column name | Data type | Description | Domain values|
|:---:|:---:|:---:|:---:|
|node_id | character varying(16) | Id of node| | |     
|minorloss | numeric(12,6) |Lower loss coefficient associated with curves, direction changes, etc. | | |      
|to_arc | character varying(16) | Id of arc, which indicates flow direction| | |   
|status | character varying(12) |Status of shortpipe, defined on [inp_typevalue](https://github.com/Giswater/giswater_dbmodel/wiki/inp_typevalue) as _inp_value_status_pipe_ |`CLOSED, CV, OPEN` | |   