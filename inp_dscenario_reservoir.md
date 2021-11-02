## Description:
Defines reservoir properties in the selected consumption demand alternative.

## Fields:

| Column name | Data type | Description | 
|:---:|:---:|:---:|
|dscenario_id| integer |Id of demand scenario, defined on [cat_dscenario](https://github.com/Giswater/giswater_dbmodel/wiki/cat_dscenario)| |  
|node_id | character varying(16) | Id of node| | |    
|pattern_id | character varying(16) |Id of pattern, defined on [inp_pattern](https://github.com/Giswater/giswater_dbmodel/wiki/ws_inp_pattern)  | | |   
|head | double precision |  Hydraulic head (elevation + pressure head) of water in the reservoir| | |