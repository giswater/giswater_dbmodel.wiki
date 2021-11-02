---
## Description:
Catalog of system typevalues which may not be modified by user. Controlled by trigger _gw_trg_typevalue_config_fk_.
## Fields:

| Column name | Data type | Description | Example | Domain values |
|:---:|:---:|:---:|:---:|:---:|
| typevalue_table | character varying(50) |Name of a typevalue table, table source of values |`config_typevalue` |`[config_typevalue, edit_typevalue, inp_typevalue, om_typevalue, plan_typevalue]`|
| typevalue_name | character varying(50)| Name of a typevalue definition, field  source of values |  `dqa_type`||