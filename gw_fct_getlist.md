***
## Description
Function that returns the information about the listed data the appear on the info form as a table.

## Input example
```TSQL
SELECT gw_fct_getlist($${
"client":{"device":4, "infoType":1, "lang":"ES", "cur_user":"test_user"},
"feature":{"tableName":"v_ui_arc_x_relations", "idName":"rid"},
"data":{"filterFields":{"arc_id":"2009"},
"pageInfo":{"orderBy":"arc_id", "orderType":"DESC", "currentPage":3}}}$$)

```

**Common input parameters:**[ (`client`, `form`, `feature`)](https://github.com/Giswater/giswater_dbmodel/wiki/PLpgSQL-function-input-parameters)

**Specific input parameters:** (`data`)<br/> 
We always work with names as much autodocumented as possible. If you feel some else please request it to info@giswater.org.

**Common output parameters:**[ (`status`, `message`, `version`)](https://github.com/Giswater/giswater_dbmodel/wiki/PLpgSQL-function-output-parameters)

**Specific output parameters:** (`body`)<br/> 
We always work with names as much autodocumented as possible. If you feel some else please request it to info@giswater.org.


## Output example
```yaml
{
  "status": "Accepted",
  "message": {
    "level": 3,
    "text": "Process done successfully"
  },
  "version": {
    "value": "3.5.003"
  },
  "body": {
    "form": {},
    "feature": {
      "featureType": "",
      "tableName": "v_ui_arc_x_relations",
      "idName": "rid"
    },
    "data": {
      "fields": [
        {
          "label": "Filter by catalog",
          "columnname": "catalog",
          "column_id": "catalog",
          "widgetname": "data_catalog",
          "widgettype": "combo",
          "widgetfunction": null,
          "widgetaction": null,
          "updateaction": null,
          "changeaction": null,
          "hidden": false,
          "widgetdim": 150,
          "datatype": "string",
          "tooltip": null,
          "placeholder": null,
          "iseditable": true,
          "orderby": 1,
          "layoutname": "lyt_data_1",
          "layoutorder": 1,
          "isparent": false,
          "ismandatory": false,
          "linkedaction": null,
          "isautoupdate": false,
          "stylesheet": null,
          "widgetcontrols": null,
          "comboIds": [
            "",
            "AIR VALVE DN50",
            "PVC25-PN16-DOM",
            "PVC25-PN16-TAP",
            "PVC32-PN16-DOM",
            "PVC32-PN16-TRA",
            "PVC50-PN16-GRE",
            "PVC50-PN16-IND",
            "PVC63-PN16-FOU"
          ],
          "comboNames": [
            "",
            "AIR VALVE DN50",
            "PVC25-PN16-DOM",
            "PVC25-PN16-TAP",
            "PVC32-PN16-DOM",
            "PVC32-PN16-TRA",
            "PVC50-PN16-GRE",
            "PVC50-PN16-IND",
            "PVC63-PN16-FOU"
          ],
          "selectedId": "2009"
        },
        {
          "label": "Filter by feature code",
          "columnname": "feature_code",
          "column_id": "feature_code",
          "widgetname": "data_feature_code",
          "widgettype": "typeahead",
          "widgetfunction": null,
          "widgetaction": null,
          "updateaction": null,
          "changeaction": null,
          "hidden": false,
          "widgetdim": 150,
          "datatype": "string",
          "tooltip": null,
          "placeholder": null,
          "iseditable": true,
          "orderby": 2,
          "layoutname": "lyt_data_1",
          "layoutorder": 2,
          "parentId": null,
          "isparent": false,
          "ismandatory": false,
          "linkedaction": null,
          "queryText": "SELECT DISTINCT feature_code AS id, feature_code AS idval FROM v_ui_arc_x_relations WHERE rid IS NOT NULL",
          "queryTextFilter": null,
          "isautoupdate": false,
          "orderById": null,
          "isNullValue": true,
          "stylesheet": null,
          "widgetcontrols": null
        },
        {
          "widgettype": "list",
          "datatype": "icon",
          "columnname": "fileList",
          "orderby": 5,
          "position": "body",
          "value": null
        }
      ],
      "pageInfo": {
        "orderBy": "arc_id",
        "orderType": "DESC",
        "currentPage": 3,
        "lastPage": 1
      }
    }
  }
}```