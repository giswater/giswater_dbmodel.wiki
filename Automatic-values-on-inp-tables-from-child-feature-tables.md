### Mains:<br>
This works with the system variable `epa_automatic_man2inp_values` but only with node features.<br>

By default status is false:<br>
`{"status":false, "values":[`<br>
`{"sourceTable":"ve_node_deposito", "query":"UPDATE inp_tank t SET minlevel = h_min, maxlevel = h_max, diameter  = diametro FROM ve_node_deposito s WHERE t.node_id = s.node_id"},`<br>
`{"sourceTable":"ve_node_valvula_reductora_pres", "query":"UPDATE inp_valve t SET pressure = pression_exit FROM ve_node_valvula_reductora_pres s WHERE t.node_id = s.node_id"}]}`<br>

### To configure:<br>
1. Change status to true<br>
2. Fill for each child feature view (sourceTable ) WRITE your own querytext wich you are looking to copy-paste values. WARNING: Use always inp tables as target tables, never use VIEWS.<br>
3. Update iseditable=false columns of v_edit_inp_* tables , wich value is automaticly triggered from child feature view (sourceTable). Ex:<br> 
`UPDATE config_form_fields SET iseditable = false WHERE formname  ='v_edit_inp_valve' AND columnname = 'pressure'`<br> 
4.Restart qgis project to apply this change.


### How does it works?<br>
1. Each new inserted/updated row on sourceTable will lauch the query updating values defined on it.<br>
2. If you try to use some kind of reverse process, trying to update this `epa_automatic_man2inp_values` on `v_edit_inp_` views, you will check that values will be not updated.<br>
3. Otherwise, if you try to update some values using `inp_` tables (not `v_edit_inp_` views), that value will be updated only on epa tables and it will not be updated on feature tables (sourceTable) and from that moment your data will have a fork.<br>