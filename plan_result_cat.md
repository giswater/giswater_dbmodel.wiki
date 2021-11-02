---
## Description:

## Fields:

| Column name | Data type | Description | Example | 
|:---:|:---:|:---:|:---:|
 result_id | integer |Id of result||
  name | character varying(30)|Name of the result||
  result_type | integer |Result type, defined on [plan_typevalue](https://github.com/Giswater/giswater_dbmodel/wiki/plan_typevalue) as _result_type_ |`Reconstruction`|
  coefficient | double precision |Coefficient value||
  tstamp |timestamp without time zone |Date and time of data insert||
  cur_user | text |Name of user||
  descript | text |Description||
  pricecat_id | character varying(30) |Id of price catalog, defined on [plan_price_cat ](https://github.com/Giswater/giswater_dbmodel/wiki/plan_price_cat )||