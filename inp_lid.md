## Description:
Defines scale-independent LID controls that can be deployed within subcatchments.
## Fields:

| Column name | Data type | Description | Domain values|
|:---:|:---:|:---:|:---:|
|id | integer|Id | | |   
|lidco_id | character varying(16)|Id of lid| | |   
|lidco_type | character varying(10)| Type of lid, defined on [inp_typevalue](https://github.com/Giswater/giswater_dbmodel/wiki/inp_typevalue) as _inp_value_lidcontrol_| `[BC, DRAIN, DRAINMAT, GR, IT, PAVEMENT, PP, RB, SOIL, STORAGE, SURFACE, VS]`| |   
|observ| text| | | | 
|log| text| | | | 