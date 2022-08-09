## Description:
Selector used to filter result data of hydraulic model. Values may be set by using **EPA result selector** located on epa toolbar.

## Fields:

| Column name | Data type | Description | 
|:---:|:---:|:---:|
|result_id | character varying(30) |Id of selected model result | | |     
|current_user | text |Name of user | | |  

## Views on which selector is being used:
* v_rpt_arc (ws)
* v_rpt_arc_all
* v_rpt_arc_hourly (ws)
* v_rpt_arc_timestep (ud)
* v_rpt_arcflow_sum (ud)
* v_rpt_arcpolload_sum (ud)
* v_rpt_comp_arc_hourly (ws)
* v_rpt_comp_node_hourly (ws)
* v_rpt_condsurcharge_sum (ud)
* v_rpt_continuity_errors (ud)
* v_rpt_critical_elements (ud)
* v_rpt_energy_usage (ws)
* v_rpt_flowclass_sum (ud)
* v_rpt_flowrouting_cont (ud)
* v_rpt_groundwater_cont (ud)
* v_rpt_high_cont_errors (ud)
* v_rpt_high_flowinest_ind (ud)
* v_rpt_hydraulic_status (ws)
* v_rpt_instability_index (ud)
* v_rpt_lidperfomance_sum (ud)
* v_rpt_node (ws)
* v_rpt_node_all 
* v_rpt_node_hourly (ws)
* v_rpt_node_timestep (ud)
* v_rpt_nodedepth_sum (ud)
* v_rpt_nodeflooding_sum (ud)
* v_rpt_nodeinflow_sum (ud)
* v_rpt_nodesurcharge_sum (ud)
* v_rpt_outfallflow_sum (ud)
* v_rpt_outfallload_sum (ud)
* v_rpt_pumping_sum (ud)
* v_rpt_qualrouting (ud)
* v_rpt_rainfall_dep (ud)
* v_rpt_routing_timestep (ud)
* v_rpt_runoff_qual (ud)
* v_rpt_runoff_quant (ud)
* v_rpt_storagevol_sum (ud)
* v_rpt_subcatchrunoff_sum (ud)
* v_rpt_subcatchwasoff_sum (ud)
* v_rpt_timestep_critelem (ud)