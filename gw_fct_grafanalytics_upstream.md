***
## Description
Function to identify network elements (arcs, nodes, connecs and gullies) upstream from selected node.

## Input example
```TSQL
SELECT gw_fct_grafanalytics_upstream($${
"client":{"device":4, "infoType":1, "lang":"ES"},
"feature":{"id":["18864"]},
"data":{}}$$)
```

## Output example
```yaml
{
  "status": "Accepted",
  "message": {
    "level": 3,
    "text": "Flow trace done successfully"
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
          "id": "2218"
        },
        "line": {
          "style": "qml",
          "id": "2218"
        }
      },
      "functionId": 2218
    },
    "layerManager": {
      "functionId": 2218,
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