## Description:
Specifies external hydrographs and pollutographs that enter the drainage system at specific nodes
## Fields:

| Column name | Data type | Description | Domain values |
|:---:|:---:|:---:|:---:|
|dscenario_id| int4|Id of descenario|| 
|node_id| varchar(50)|Id of node||
|order_id| int4|Id||
|timser_id| varchar(16)| Id of timeseries, defined on [inp_timeseries](https://github.com/Giswater/giswater_dbmodel/wiki/ud_inp_timeseries)|| 
|format_type| text|||
|mfactor| numeric(12, 4)|Factor that converts the inflow’s mass flow rate units into the project’s mass units per second||
|sfactor| numeric(12, 4)|Scaling factor that multiplies the recorded time series values||
|base| numeric(12, 4)|Constant baseline value added to the time series value||
|pattern_id| varchar(16)|Id of pattern, defined on [inp_pattern](https://github.com/Giswater/giswater_dbmodel/wiki/ud_inp_pattern)|| 