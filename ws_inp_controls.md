## Description:
Defines simple controls that modify links based on a single condition.
## Fields:

| Column name | Data type | Description | Syntax form|
|:---:|:---:|:---:|:---:|
|id | serial | Id | | |  
|sector_id | character varying(16) | Id of hydraulic sector| | | 
|text | text | Control definition|`LINK arc_id status IF NODE node_id ABOVE/BELOW value` <br> `LINK arc_id status AT TIME time` <br> `LINK arc_id status AT CLOCKTIME clocktime AM/PM` | | 
|active | boolean | If true, control is being used on model| | |