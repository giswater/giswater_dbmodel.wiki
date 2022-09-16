## Description:
Defines the dscenario connection nodes contained in the network. Data is related to a selected dscenario.
## Fields:
| Column name | Data type | Description | Example |
|:---:|:---:|:---:|:---:|
|dscenario_id |integer| Id of dscenario| | | 
|connec_id | character varying(16) | Id of connec| | | 
|demand| numeric(12,6)|Nominal water demand |`0.002500`|
|pattern_id| character varying(16)|character varying(16) | Id of time pattern, defined on [inp_pattern](https://github.com/Giswater/giswater_dbmodel/wiki/ws_inp_pattern)|`pattern_03`|
|peak_factor| numeric(12,4)|Ratio of the maximum flow to the average daily flow in a water system used in calculation of water balances||
|status| varchar(16)|Status of pipe, defined on [inp_typevalue](https://github.com/Giswater/giswater_dbmodel/wiki/inp_typevalue) as _inp_value_status_pipe_|`CLOSED, CV, OPEN`|
|minorloss| float|Lower loss coefficient associated with curves, direction changes, etc.||,
|custom_roughness| float|double precision| Customized roughness||
|custom_length| float|double precision| Customized length||
|custom_dint| float|Customized interior diameter||