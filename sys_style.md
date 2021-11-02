---
## Description:
System catalog of styles applicable on qgis layers.

## Fields:

| Column name | Data type | Description | Example | Domain values |
|:---:|:---:|:---:|:---:|:---:|
| id| serial | Id| `101`||
| idval | text | Name of the style definition | `v_edit_arc`||
| styletype | character varying(30)| Type of definition structure |`qml` |`[qml]`|
| stylevalue | text | Qml definition of a style | ||
| active | boolean | If true, catalog value is being used |`TRUE` ||