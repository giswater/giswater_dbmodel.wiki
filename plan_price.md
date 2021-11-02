---
## Description:
Catalog of prices for planification sector.
## Fields:

| Column name | Data type | Description | Example | 
|:---:|:---:|:---:|:---:|
id | character varying(16)  |Id of price|`A_PVC110_PN16`|
  unit | character varying(5)  |Measurement unit|`m`|
  descript | character varying(100)  |Descript ||
  text | text |Descript ||
  price | numeric(12,4)|Price value|`20.0900`|
  pricecat_id | character varying(16)|Id of price catalog, defined on [plan_price_cat](https://github.com/Giswater/giswater_dbmodel/wiki/plan_price_cat)|`PRICES DB-2018`|
