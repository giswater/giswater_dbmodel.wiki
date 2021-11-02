## Description:
Catalog values used on plan tables. Catalog of typevalues for network planification.
## Fields:

| Column name | Data type | Description | Example |
|:---:|:---:|:---:|:---:|
typevalue | character varying(50) | User defined name of typevalue catalog| `visit_status` |  
id | character varying(30) | Id inserted on database| `2`|
idval | character varying(100) | Value showed to user  |`PLANNED` |
descript | text | Description| `Psector planned`|
addparam | json | Additional parameters| |


List of defined system typevalues:<br>
* psector_status