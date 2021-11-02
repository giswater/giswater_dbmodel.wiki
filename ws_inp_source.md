## Description:
Defines locations of water quality sources.
## Fields:

| Column name | Data type | Description | Example |
|:---:|:---:|:---:|:---:|
|node_id | character varying(16) |Id of node | | |  
|sourc_type | character varying(18) |Type of source, defined on [inp_typevalue](https://github.com/Giswater/giswater_dbmodel/wiki/inp_typevalue) as _inp_typevalue_source_ |`CONCEN, MASS, FLOWPACED, SETPOINT` | |   
|quality | numeric(12,6) |Baseline source strength | | |  
|pattern_id | character varying(16) | Id of pattern, defined on [inp_pattern](https://github.com/Giswater/giswater_dbmodel/wiki/ws_inp_pattern)  | | |