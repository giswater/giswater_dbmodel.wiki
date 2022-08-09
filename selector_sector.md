## Description:
Selector used to filter data by hydraulic sector. It's being used while exporting data into inp file and later modelling it using EPANET or SWMM.

## Fields:
| Column name | Data type | Description |
|:---:|:---:|:---:|
|sector_id | integer |Id of selected hydraulic sector| | |  
|current_user | text | Name of user| | |  

## Views on which selector is being used:
* v_edit_inp_conduit (ud)
* v_edit_inp_connec (ws)
* v_edit_inp_dscenario_demand(ws)
* v_edit_inp_divider (ud)
* v_edit_inp_inlet (ws)
* v_edit_inp_junction
* v_edit_inp_orifice (ud)
* v_edit_inp_outfall (ud)
* v_edit_inp_outlet (ud)
* v_edit_inp_pipe (ws)
* v_edit_inp_pump
* v_edit_inp_reservoir (ws)
* v_edit_inp_shortpipe (ws)
* v_edit_inp_storage (ud)
* v_edit_inp_subcatchment (ud)
* v_edit_inp_tank (ws)
* v_edit_inp_virtual (ud)
* v_edit_inp_virtualvalve (ws)
* v_edit_inp_weir (ud)
* v_edit_macrosector
* v_edit_sector 
* vi_controls (ud)
* vi_parent_arc 
* vi_parent_connec (ws)
* vi_rules (ws)

