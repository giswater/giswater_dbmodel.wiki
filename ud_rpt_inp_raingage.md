---
## Description:
Table to store results for raingages.

## Fields:
| Column name | Data type | Description | 
|:---:|:---:|:---:|
| result_id | character varying(30) | Description |||
| rg_id | character varying(16) | Description ||
| form_type | character varying(12) | Description ||
| intvl | character varying(10) | Description ||
| scf | numeric(12, 4) | Description ||
| rgage_type | character varying(18) | Description ||
| timser_id | character varying(16) | Description ||
| fname | character varying(254) | Description ||
| sta | character varying(12) | Description ||
| units| character varying(3) | Description ||
| the_geom | geometry(point, 25831) | Description ||
| expl_id | integer | Description ||
| muni_id | integer | Description ||