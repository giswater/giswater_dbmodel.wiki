## Description:
Selector used to filter mincut results. Available only on WS project. It's automatically filled in with the result_id of the last executed process and user's name.
## Fields:

| Column name | Data type | Description | 
|:---:|:---:|:---:|
|result_id | integer | Id of result | | |
|cur_user | text |Name of user | | |

## Views on which selector is being used:
* v_om_mincut
* v_om_mincut_arc
* v_om_mincut_connec
* v_om_mincut_hydrometer
* v_om_mincut_initpoint
* v_om_mincut_node
* v_om_mincut_polygon
* v_om_mincut_valve

