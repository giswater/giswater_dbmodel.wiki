There are some useful variables (dual variables) which may have dual value in function of the state-of-the-art of the project (INVENTORY SIDE & EPA SIDE). In order to make easy the initial migration and after to make stable the production environment, you could enable or disable some functions. Here you can take a look:

## WS & UD PROJECTS<br/>
**SYSTEM PARAMETERS [CONFIG_PARAM_SYSTEM]**<br/>
**edit_arc_searchnodes**:<br/>
Enable/disable and set the buffer of the ability to look for arcs final nodes.<br/>
FALSE on initial load. TRUE on production environment.<br/>
**edit_arc_samenode_control**:<br/>
Enable/disable control of arcs with the same node at the beginning and at the end.<br/>
FALSE on initial load. TRUE on production environment.<br/>
**edit_state_topocontrol**:<br/>
To enable or disable state topology rules for arcs.<br/>
FALSE on initial load. TRUE on production environment.<br/>
**edit_node_proximity**:<br/>
Enable/disable control of inserting duplicated nodes.Minimum accepted distance between two nodes<br/>
FALSE on initial load. TRUE on production environment.<br/>
**edit_connec_proximity**:<br/>
Enable/disable control of inserting duplicated connec.Minimum accepted distance between two connecs.<br/>
FALSE on initial load. TRUE on production environment.<br/>
**edit_arc_divide [setArcObsolete]**<br/>
FALSE on initial load. TRUE on production environment to store all changes of network.<br/>
**edit_feature_auto_builtdate**<br/>
FALSE on initial load. TRUE on production environment to set builtdate to now() while inserting new data.<br/>
**edit_connect_autoupdate_fluid**<br/>
FALSE on initial load in order to import data es they were in a data source. TRUE on production environment to set fluid type the same as the one assigned to arc to which connec or gully connects.<br/>
**edit_link_update_connecrotation**<br/>
FALSE on initial load in order to do NOT MODIFY column rotate for connects. TRUE (or not) on production environment (if you like) to set rotation column according the link's direction<br/>

**USER PARAMETERS [CONFIG_PARAM_USER]**<br/>
**edit_noderotation_update_dsbl**<br/>
TRUE on initial load in order to do NOT MODIFY column rotate for nodes. FALSE (or not) on production environment (if you like) to set rotation column according the arc's direction<br/>


## WS PROJECTS<br/>
**SYSTEM PARAMETERS [CONFIG_PARAM_SYSTEM]**<br/>
**utils_graphanalytics_status [sector][dma][dqa][presszone]**:<br/>
FALSE on initial load, TRUE on production environment AND when mapzone graph is fully configured.<br/>

## UD PROJECTS<br/>
**SYSTEM PARAMETERS [CONFIG_PARAM_SYSTEM]**<br/>
**edit_gully_proximity**:<br/>
Enable/disable control of inserting duplicated gullies.Minimum accepted distance between two gullies.<br/>
FALSE on initial load. TRUE on production environment.<br/>
**edit_slope_direction**:<br/>
If true, the direction of the arc is fixed by the slope.<br/>
FALSE on initial load, TRUE on production environment AND when you are sure your depth data for nodes and arcs are OK.<br/>


