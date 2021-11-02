## Description:
Catalog values used on inventory tables. Table for defining values for comboboxes on info forms.

## Fields:

| Column name | Data type | Description | Example |
|:---:|:---:|:---:|:---:|
typevalue | character varying(50) | User defined name of typevalue catalog|`value_review_status` |  
id | character varying(30) |Id inserted on database | `1`|
idval | character varying(100) | Value showed to user |`Data modified` |
descript | text |Description |`Changes in the data, not in the geometry` |
addparam | json | Additional parameters| |

List of defined system typevalues:<br>
* dqa_type
* man_addfields_cat_datatype
* sector_type
* value_review_status
* value_review_validation
* value_verified