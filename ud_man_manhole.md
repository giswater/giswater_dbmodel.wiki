---
## Description:
Inventory table, that stores id and specific data of features with system id **MANHOLE**.

## Fields:

| Column name | Data type | Description | 
|:---:|:---:|:---:|
|node_id | character varying(16) | Id of node|
|length | numeric(12,3) | Length of the element| |
|width | numeric(12,3) | Width of the element | |
|sander_depth | numeric(12,3) | Depth of sediment box| |
|prot_surface | boolean | If true, element is protection against erosion| |
|inlet | boolean | If true, element is an inlet| |
|bottom_channel | boolean | If true, element has an inferior channel | |
|accessibility | character varying(16) | Accessibility| |
|step_pp| integer| | |
|step_fe| integer| | |
|step_replace| integer| | |
|cover| text| | |