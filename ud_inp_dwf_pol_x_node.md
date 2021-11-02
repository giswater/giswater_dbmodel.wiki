## Description:
Specifies dry weather flow and relation between pollutant and node.
## Fields:

| Column name | Data type | Description | 
|:---:|:---:|:---:|
|poll_id | character varying(16)|Id of pollutant, defined on [inp_pollutant](https://github.com/Giswater/giswater_dbmodel/wiki/ud_inp_pollutant) | | | |node_id | character varying(50)| Id of node| | |   
|value | numeric(12,7)|Value of dwf | | |
|pat1 | character varying(16)|Id of pattern, defined on [inp_pattern](https://github.com/Giswater/giswater_dbmodel/wiki/ud_inp_pattern)| | |
|pat2 | character varying(16)|Id of pattern, defined on [inp_pattern](https://github.com/Giswater/giswater_dbmodel/wiki/ud_inp_pattern)| | |
|pat3 | character varying(16)|Id of pattern, defined on [inp_pattern](https://github.com/Giswater/giswater_dbmodel/wiki/ud_inp_pattern)| | |
|pat4 | character varying(16)|Id of pattern, defined on [inp_pattern](https://github.com/Giswater/giswater_dbmodel/wiki/ud_inp_pattern)| | |
|dwfscenario_id | integer| Id of dwf scenario, defined on [cat_dwf_scenario](https://github.com/Giswater/giswater_dbmodel/wiki/cat_dwf_scenario)| | |