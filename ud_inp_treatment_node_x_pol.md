## Description:
Specifies the degree of treatment received by pollutants at specific nodes of the drainage system.
## Fields:

| Column name | Data type | Description | 
|:---:|:---:|:---:|
|node_id | character varying(50)| Id of node where treatment occurs| | |   
|poll_id | character varying(16)|Id of pollutant, defined on [inp_pollutant](https://github.com/Giswater/giswater_dbmodel/wiki/ud_inp_pollutant) | | |   
|function | character varying(100)| Mathematical function expressing treatment result in terms of pollutant concentrations, pollutant removals, and other standard variables | | |   