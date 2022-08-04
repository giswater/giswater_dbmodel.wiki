***
## Description
Function to identify network elements (arcs, nodes, connecs and gullies) downstream from selected node.

## Input example
```TSQL
SELECT gw_fct_graphanalytics_downstream($${
"client":{"device":4, "infoType":1, "lang":"ES", "cur_user":"test_user"},
"feature":{"id":["20607"]},
"data":{}}$$)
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
    "text": "Flow exit done successfully"
  },
  "version": "3.5.002",
  "body": {
    "form": {},
    "data": {
      "info": {
        "geometryType": "",
        "values": {}
      },
      "point": {
        "geometryType": "",
        "features": []
      },
      "line": {
        "geometryType": "",
        "features": []
      },
      "polygon": {
        "geometryType": "",
        "features": []
      }
    },
    "returnManager": {
      "style": {
        "point": {
          "style": "qml",
          "id": "2214"
        },
        "line": {
          "style": "qml",
          "id": "2214"
        }
      },
      "functionId": 2214
    },
    "layerManager": {
      "functionId": 2214,
      "visible": [
        {
          "v_anl_flow_node": {
            "style_id": 109,
            "geom_field": "the_geom",
            "pkey_field": "id",
            "group_layer": null
          }
        },
        {
          "v_anl_flow_gully": {
            "style_id": 108,
            "geom_field": "the_geom",
            "pkey_field": "gully_id",
            "group_layer": null
          }
        },
        {
          "v_anl_flow_connec": {
            "style_id": 107,
            "geom_field": "the_geom",
            "pkey_field": "connec_id",
            "group_layer": null
          }
        },
        {
          "v_anl_flow_arc": {
            "style_id": 106,
            "geom_field": "the_geom",
            "pkey_field": "id",
            "group_layer": null
          }
        }
      ]
    }
  }
}
```