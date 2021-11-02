## Description:
Specifies the parameters that describe rainfall-dependent infiltration/inflow (RDII) entering the drainage system at specific nodes.
## Fields:

| Column name | Data type | Description | 
|:---:|:---:|:---:|
|node_id | character varying(50)|Id of node | | |   
|hydro_id | character varying(16)|Id of hydrograph, defined on [ud_inp_hydrograph](https://github.com/Giswater/giswater_dbmodel/wiki/ud_inp_hydrograph_id) | | |   
|sewerarea | numeric(16,6)|Area of the sewershed which contributes RDII to the node | | |   