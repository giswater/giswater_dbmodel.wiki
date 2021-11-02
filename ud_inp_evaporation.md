## Description:
Specifies how daily evaporation rates vary with time for the study area.
## Fields:

| Column name | Data type | Description | Domain values|
|:---:|:---:|:---:|:---:|
|evap_type | character varying(16)|Evaporation type, defined on [inp_typevalue](https://github.com/Giswater/giswater_dbmodel/wiki/inp_typevalue) as _inp_typevalue_evap_ |`[CONSTANT, DRY_ONLY, FILE, RECOVERY, TEMPERATURE, TIMESERIES]` | |  
|value | text|Evaporation value | | |