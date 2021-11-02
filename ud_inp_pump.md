## Description:
Identifies each pump of the drainage system.
## Fields:

| Column name | Data type | Description |  Domain values|
|:---:|:---:|:---:|:---:|
|arc_id | character varying(16)| Id of arc| | |   
|curve_id | character varying(16)|Id of curve, defined  [inp_curve](https://github.com/Giswater/giswater_dbmodel/wiki/ud_inp_curve) | | |   
|status | character varying(3)|Status at start of simulation | `[ON, OFF]`| |   
|startup | numeric(12,4)|Depth at inlet node when pump turns on  | | |   
|shutoff | numeric(12,4)|Depth at inlet node when pump turns off| | |   