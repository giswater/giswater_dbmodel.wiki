---
## Description:
Catalog of main system feature's type.

## Fields:

| Column name | Data type | Description  | Example | Domain values |
|:---:|:---:|:---:|:---:|:---:|
| id | character varying(30) | System id of feature type|`ARC` | `[ARC, CONNEC, GULLY, ELEMENT, LINK, NODE, VNODE]` |
| classlevel | smallint  | Defines importance level of network elements| `1`|  `[1 - ARC, NODE; 2 - CONNEC, GULLY; 3 - ELEMENT; 4 - LINK; 5 - VNODE]`|