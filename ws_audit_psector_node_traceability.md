---
## Description:
Traceability table where information about nodes of executed or canceled psectors are stored. In the first rows you can find information from plan_psector_x_node and after that an exact copy of the node table.

Features on that table no longer exists on inventroy tables.

## Node fields:

| Column name | Data type | Description | 
|:---:|:---:|:---:|
|id | serial4 | Id (automatically assigned on insert) | |
|psector_id | int4 | Id of psector | |
|psector_state | int2 | State of psector | |
|doable | bool | If true, feature value enters into calculation of psector budget | |
|addparam| json | Additional parameters | |
|audit_tstamp| timestamp |Date and time of audit data insert  | |
|audit_user| text|User that executed the action of change psector status | |
|action|varchar(16)|Establish if the psector was Executed or Canceled | |