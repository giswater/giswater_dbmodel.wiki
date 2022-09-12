## Description:
Supplement to inp_junction section for defining multiple water demands at junction nodes
## Fields:

| Column name | Data type | Description | Example |
|:---:|:---:|:---:|:---:|
|id |serial|Id||
|dscenario_id | integer | Id of demand scenario, defined on [cat_dscenario](https://github.com/Giswater/giswater_dbmodel/wiki/cat_dscenario)|`1` | | 
|feature_id | character varying(16) | Id of feature| | | 
|feature_type| character varying(16)|Key word|`NODE, LINK`|
|demand | numeric(12,6) | Water demand value  |`8.000` | | 
|pattern_id | character varying(16) | Id of pattern, defined on [inp_pattern] (https://github.com/Giswater/giswater_dbmodel/wiki/ws_inp_pattern)|`pattern_03` | | 
|demand_type | character varying(18) | Type of demand, defined on [inp_typevalue](https://github.com/Giswater/giswater_dbmodel/wiki/inp_typevalue) as _inp_value_demandtype_| `NODE ESTIMATED`| | 
|source| text|Process source||






