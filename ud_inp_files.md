## Description:
Identifies optional interface files used or saved by a run.
## Fields:

| Column name | Data type | Description | Example |
|:---:|:---:|:---:|:---:|
|id | integer| Id | | |
|actio_type | character varying(18)| Action type, defined on [inp_typevalue](https://github.com/Giswater/giswater_dbmodel/wiki/inp_typevalue) as _inp_value_files_actio_|`[SAVE, USE]` | |
|file_type | character varying(18)| File type, defined on [inp_typevalue](https://github.com/Giswater/giswater_dbmodel/wiki/inp_typevalue) as inp_value_files_type_| `[HOTSTART, INFLOWS, OUTFLOWS, RAINFALL, RDII, RUNOFF]`| |
|fname | character varying(254)| File name | | |
|active | boolean| If true, files is used| | |