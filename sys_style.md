---
## Description:
System catalog of styles applicable on qgis layers.

## Fields:

| Column name | Data type | Description | Example | Domain values |
|:---:|:---:|:---:|:---:|:---:|
| layername | text | Description | ||
| styleconfig_id | int | Description | ||
| styletype | character varying(30)| Type of definition structure |`qml` |`[qml]`|
| stylevalue | text | Qml definition of a style | ||
| active | boolean | If true, catalog value is being used |`TRUE` ||