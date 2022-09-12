## Description:
Supplement to inp_junction section for defining multiple water demands at junction nodes
## Fields:

| Column name | Data type | Description | Example |
|:---:|:---:|:---:|:---:|
|sector_id| integer|Id of sector||
|cat_period_id| character varying(16)|character varying (100) | Id of a period, defined on table [ext_cat_period](https://github.com/Giswater/giswater_dbmodel/wiki/hydrometer-catalogs)||
|effc| double precision|||
|minc| double precision|||
|maxc| double precision|||
|pattern_id| character varying(16)|Id of a pattern, defined on table [inp_pattern](https://github.com/Giswater/giswater_dbmodel/wiki/ws_inp_pattern)|`pattern_01`||