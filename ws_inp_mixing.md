## Description:
Identifies the model that governs mixing within storage tanks
## Fields:

| Column name | Data type | Description | Domain values|
|:---:|:---:|:---:|:---:|
|node_id | character varying(16) |Id of node (tank) | | |   
|mix_type | character varying(18) | MIxing model, defined on [inp_typevalue](https://github.com/Giswater/giswater_dbmodel/wiki/inp_typevalue) as _inp_value_mixing_|`[2COMP, FIFO, LIFO,MIXED]` | |   
|value | numeric | Compartment volume| | |   