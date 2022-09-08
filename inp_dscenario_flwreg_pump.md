## Description:
Identifies each pump of the drainage system, which acts as flow regulator.
## Fields:

| Column name | Data type | Description | Example |
|:---:|:---:|:---:|:---:|
|dscenario_id| int4|Id of dscenario|| 
|nodarc_id| varchar(20)|Id of nodarc|| |curve_id| varchar(16)|character varying(16)|Id of curve, defined  [inp_curve](https://github.com/Giswater/giswater_dbmodel/wiki/ud_inp_curve)|| NOT NULL,
|status| varchar(3)|Status at start of simulation|`[ON, OFF]`|
|startup| numeric(12, 4)|Depth at inlet node when pump turns on|| 
|shutoff| numeric(12, 4)|Depth at inlet node when pump turns off||