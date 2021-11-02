---
## Description:
Configuration of layer info.
## Fields:

| Column name | Data type | Description | Example | Domain values |
|:---:|:---:|:---:|:---:|:---:|
| layer_id| text | Name of published layer |`v_edit_arc` ||
| is_parent | boolean |If true, layer has a parent layer | `TRUE`| |
| tableparent_id | text | Name of a parent layer |`vp_basic_arc` ||
| is_editable | boolean |If true, layer is editable | `TRUE`||
| tableinfo_id | text |  |||
| formtemplate | text |Name of form template, defined on [config_typevalue](https://github.com/Giswater/giswater_dbmodel/wiki/config_typevalue) as _formtemplate_typevalue_ | `info_feature`|`[visit, info_generic, dimensioning, info_feature]`|
| headertext | text | Header name of form| `Arc`| |
| orderby | integer |Order of info  |`2` | |
| link_id | text | Link field| | |
| is_tiled | boolean | If true, layer is tiled on web | ||
| tableparentepa_id | text |Epa parent table related to layer | `vp_epa_node`|`[vp_epa_arc, vp_epa_node]`|
| addparam | json | Additional parameters | | |