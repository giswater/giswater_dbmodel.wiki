## Description:
Selector used to filter result data of hydraulic model in order to compare it with data selected using [selector_rpt_main](https://github.com/Giswater/giswater_dbmodel/wiki/selector_rpt_main). Values may be set by using **EPA result selector** located on epa toolbar.
## Fields:

| Column name | Data type | Description |
|:---:|:---:|:---:|
|result_id | character varying(30) |Id of selected model result | | |
|current_user | text | Name of user| | |

## Views on which selector is being used:
**WS**
* v_rpt_comp_arc 
* v_rpt_comp_arc_hourly 
* v_rpt_comp_energy_usage 
* v_rpt_comp_hydraulic_status 
* v_rpt_comp_node 
* v_rpt_comp_node_hourly 

**UD**
* v_rpt_arc_compare_all 
* v_rpt_comp_arcflow_sum 
* v_rpt_comp_condsurcharge_sum 
* v_rpt_comp_continuity_errors 
* v_rpt_comp_critical_elements 
* v_rpt_comp_flowclass_sum 
* v_rpt_comp_flowrouting_cont 
* v_rpt_comp_groundwater_cont 
* v_rpt_comp_high_cont_errors 
* v_rpt_comp_high_flowinest_ind 
* v_rpt_comp_instability_index 
* v_rpt_comp_lidperfomance_sum 
* v_rpt_comp_nodedepth_sum 
* v_rpt_comp_nodeflooding_sum 
* v_rpt_comp_nodeinflow_sum 
* v_rpt_comp_nodesurcharge_sum 
* v_rpt_comp_outfallflow_sum 
* v_rpt_comp_outfallload_sum 
* v_rpt_comp_pumping_sum 
* v_rpt_comp_qualrouting 
* v_rpt_comp_rainfall_dep 
* v_rpt_comp_routing_timestep 
* v_rpt_comp_runoff_qual 
* v_rpt_comp_runoff_quant 
* v_rpt_comp_storagevol_sum 
* v_rpt_comp_subcatchrunoff_sum 
* v_rpt_comp_subcatchwasoff_sum 
* v_rpt_comp_timestep_critelem 
* v_rpt_node_compare_all 



