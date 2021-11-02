---
## Description:
Configuration of network inlets, used for graph processes.

## Fields:

| Column name | Data type | Description | Example | 
|:---:|:---:|:---:|:---:|
| node_id | character varying(16) | Id of inlet  | `113766`||
| expl_id | integer | Exploitation | `1`| |
| parameters | json | Additional parameters, definition of inlet arc | `{"inletArc":["114145"]}`|| 
| active| boolean | If true, inlet is used in the process| ||