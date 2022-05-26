***
## Description
Get dialog and values for specific feature if exists given point coordinates
## Input example
```TSQL
SELECT gw_fct_getinfofromcoordinates($${
"client":{"device":4, "infoType":1, "lang":"ES"},
"form":{}, "feature":{},
"data":{"activeLayer":"v_edit_node", "visibleLayer":["v_edit_node","ve_arc"], 
"coordinates":{"epsg":25831, "xcoord":419386.5, "ycoord":4576396.2, "zoomRatio":1000}}}$$)
```
**Common input parameters:**[ (`client`, `form`, `feature`)](https://github.com/Giswater/giswater_dbmodel/wiki/PLpgSQL-function-input-parameters)

**Specific input parameters:** (`data`)<br/> 
We always work with names as much autodocumented as possible. If you feel some parameter need to be explained, please request it to info@giswater.org.

**Common output parameters:**[ (`client`, `form`, `feature`)](https://github.com/Giswater/giswater_dbmodel/wiki/PLpgSQL-function-input-parameters)

**Specific output parameters:** (`data`)<br/> 
We always work with names as much autodocumented as possible. If you feel some parameter need to be explained, please request it to info@giswater.org.



## Output example
```yaml
{
  "status": "Accepted",
  "message": {},
  "version": {
    "value": "3.5.003"
  },
  "body": {
    "form": {
      "template": "info_feature",
      "headerText": "Node",
      "visibleTabs": [
        {
          "tabName": "tab_event",
          "tabLabel": "OM",
          "tooltip": "List of events",
          "tabFunction": null,
          "tabactions": [
            {
              "disabled": false,
              "actionName": "actionEdit",
              "actionTooltip": "Edit"
            },
            {
              "disabled": false,
              "actionName": "actionZoom",
              "actionTooltip": "Zoom In"
            },
            {
              "disabled": false,
              "actionName": "actionCentered",
              "actionTooltip": "Center"
            },
            {
              "disabled": false,
              "actionName": "actionZoomOut",
              "actionTooltip": "Zoom Out"
            },
            {
              "disabled": false,
              "actionName": "actionCatalog",
              "actionTooltip": "Change Catalog"
            },
            {
              "disabled": false,
              "actionName": "actionWorkcat",
              "actionTooltip": "Add Workcat"
            },
            {
              "disabled": false,
              "actionName": "actionCopyPaste",
              "actionTooltip": "Copy Paste"
            },
            {
              "disabled": false,
              "actionName": "actionLink",
              "actionTooltip": "Open Link"
            },
            {
              "disabled": false,
              "actionName": "actionHelp",
              "actionTooltip": "Help"
            },
            {
              "disabled": false,
              "actionName": "actionGetParentId",
              "actionTooltip": "Set parent_id"
            },
            {
              "disabled": false,
              "actionName": "actionRotation",
              "actionTooltip": "Rotation"
            }
          ]
        },
        {
          "tabName": "tab_data",
          "tabLabel": "Data",
          "tooltip": "Data",
          "tabFunction": null,
          "tabactions": [
            {
              "disabled": false,
              "actionName": "actionEdit",
              "actionTooltip": "Edit"
            },
            {
              "disabled": false,
              "actionName": "actionZoom",
              "actionTooltip": "Zoom In"
            },
            {
              "disabled": false,
              "actionName": "actionCentered",
              "actionTooltip": "Center"
            },
            {
              "disabled": false,
              "actionName": "actionZoomOut",
              "actionTooltip": "Zoom Out"
            },
            {
              "disabled": false,
              "actionName": "actionCatalog",
              "actionTooltip": "Change Catalog"
            },
            {
              "disabled": false,
              "actionName": "actionWorkcat",
              "actionTooltip": "Add Workcat"
            },
            {
              "disabled": false,
              "actionName": "actionCopyPaste",
              "actionTooltip": "Copy Paste"
            },
            {
              "disabled": false,
              "actionName": "actionLink",
              "actionTooltip": "Open Link"
            },
            {
              "disabled": false,
              "actionName": "actionHelp",
              "actionTooltip": "Help"
            },
            {
              "disabled": false,
              "actionName": "actionGetParentId",
              "actionTooltip": "Set parent_id"
            },
            {
              "disabled": false,
              "actionName": "actionRotation",
              "actionTooltip": "Rotation"
            }
          ]
        },
        {
          "tabName": "tab_elements",
          "tabLabel": "Elem",
          "tooltip": "List of related elements",
          "tabFunction": null,
          "tabactions": [
            {
              "disabled": false,
              "actionName": "actionEdit",
              "actionTooltip": "Edit"
            },
            {
              "disabled": false,
              "actionName": "actionZoom",
              "actionTooltip": "Zoom In"
            },
            {
              "disabled": false,
              "actionName": "actionCentered",
              "actionTooltip": "Center"
            },
            {
              "disabled": false,
              "actionName": "actionZoomOut",
              "actionTooltip": "Zoom Out"
            },
            {
              "disabled": false,
              "actionName": "actionCatalog",
              "actionTooltip": "Change Catalog"
            },
            {
              "disabled": false,
              "actionName": "actionWorkcat",
              "actionTooltip": "Add Workcat"
            },
            {
              "disabled": false,
              "actionName": "actionCopyPaste",
              "actionTooltip": "Copy Paste"
            },
            {
              "disabled": false,
              "actionName": "actionLink",
              "actionTooltip": "Open Link"
            },
            {
              "disabled": false,
              "actionName": "actionHelp",
              "actionTooltip": "Help"
            },
            {
              "disabled": false,
              "actionName": "actionGetParentId",
              "actionTooltip": "Set parent_id"
            },
            {
              "disabled": false,
              "actionName": "actionRotation",
              "actionTooltip": "Rotation"
            }
          ]
        },
        {
          "tabName": "tab_documents",
          "tabLabel": "Doc",
          "tooltip": "List of documents",
          "tabFunction": null,
          "tabactions": [
            {
              "disabled": false,
              "actionName": "actionEdit",
              "actionTooltip": "Edit"
            },
            {
              "disabled": false,
              "actionName": "actionZoom",
              "actionTooltip": "Zoom In"
            },
            {
              "disabled": false,
              "actionName": "actionCentered",
              "actionTooltip": "Center"
            },
            {
              "disabled": false,
              "actionName": "actionZoomOut",
              "actionTooltip": "Zoom Out"
            },
            {
              "disabled": false,
              "actionName": "actionCatalog",
              "actionTooltip": "Change Catalog"
            },
            {
              "disabled": false,
              "actionName": "actionWorkcat",
              "actionTooltip": "Add Workcat"
            },
            {
              "disabled": false,
              "actionName": "actionCopyPaste",
              "actionTooltip": "Copy Paste"
            },
            {
              "disabled": false,
              "actionName": "actionLink",
              "actionTooltip": "Open Link"
            },
            {
              "disabled": false,
              "actionName": "actionHelp",
              "actionTooltip": "Help"
            },
            {
              "disabled": false,
              "actionName": "actionGetParentId",
              "actionTooltip": "Set parent_id"
            },
            {
              "disabled": false,
              "actionName": "actionRotation",
              "actionTooltip": "Rotation"
            }
          ]
        },
        {
          "tabName": "tab_plan",
          "tabLabel": "Cost",
          "tooltip": "List of costs",
          "tabFunction": null,
          "tabactions": [
            {
              "disabled": false,
              "actionName": "actionEdit",
              "actionTooltip": "Edit"
            },
            {
              "disabled": false,
              "actionName": "actionZoom",
              "actionTooltip": "Zoom In"
            },
            {
              "disabled": false,
              "actionName": "actionCentered",
              "actionTooltip": "Center"
            },
            {
              "disabled": false,
              "actionName": "actionZoomOut",
              "actionTooltip": "Zoom Out"
            },
            {
              "disabled": false,
              "actionName": "actionCatalog",
              "actionTooltip": "Change Catalog"
            },
            {
              "disabled": false,
              "actionName": "actionWorkcat",
              "actionTooltip": "Add Workcat"
            },
            {
              "disabled": false,
              "actionName": "actionCopyPaste",
              "actionTooltip": "Copy Paste"
            },
            {
              "disabled": false,
              "actionName": "actionLink",
              "actionTooltip": "Open Link"
            },
            {
              "disabled": false,
              "actionName": "actionHelp",
              "actionTooltip": "Help"
            },
            {
              "disabled": false,
              "actionName": "actionGetParentId",
              "actionTooltip": "Set parent_id"
            },
            {
              "disabled": false,
              "actionName": "actionRotation",
              "actionTooltip": "Rotation"
            }
          ]
        },
        {
          "tabName": "tab_event",
          "tabLabel": "OM",
          "tooltip": "List of events",
          "tabFunction": null,
          "tabactions": [
            {
              "disabled": false,
              "actionName": "actionEdit",
              "actionTooltip": "Edit"
            },
            {
              "disabled": false,
              "actionName": "actionZoom",
              "actionTooltip": "Zoom In"
            },
            {
              "disabled": false,
              "actionName": "actionCentered",
              "actionTooltip": "Center"
            },
            {
              "disabled": false,
              "actionName": "actionZoomOut",
              "actionTooltip": "Zoom Out"
            },
            {
              "disabled": false,
              "actionName": "actionCatalog",
              "actionTooltip": "Change Catalog"
            },
            {
              "disabled": false,
              "actionName": "actionWorkcat",
              "actionTooltip": "Add Workcat"
            },
            {
              "disabled": false,
              "actionName": "actionCopyPaste",
              "actionTooltip": "Copy Paste"
            },
            {
              "disabled": false,
              "actionName": "actionLink",
              "actionTooltip": "Open Link"
            },
            {
              "disabled": false,
              "actionName": "actionHelp",
              "actionTooltip": "Help"
            },
            {
              "disabled": false,
              "actionName": "actionGetParentId",
              "actionTooltip": "Set parent_id"
            },
            {
              "disabled": false,
              "actionName": "actionRotation",
              "actionTooltip": "Rotation"
            }
          ]
        },
        {
          "tabName": "tab_data",
          "tabLabel": "Data",
          "tooltip": "Data",
          "tabFunction": null,
          "tabactions": [
            {
              "disabled": false,
              "actionName": "actionEdit",
              "actionTooltip": "Edit"
            },
            {
              "disabled": false,
              "actionName": "actionZoom",
              "actionTooltip": "Zoom In"
            },
            {
              "disabled": false,
              "actionName": "actionCentered",
              "actionTooltip": "Center"
            },
            {
              "disabled": false,
              "actionName": "actionZoomOut",
              "actionTooltip": "Zoom Out"
            },
            {
              "disabled": false,
              "actionName": "actionCatalog",
              "actionTooltip": "Change Catalog"
            },
            {
              "disabled": false,
              "actionName": "actionWorkcat",
              "actionTooltip": "Add Workcat"
            },
            {
              "disabled": false,
              "actionName": "actionCopyPaste",
              "actionTooltip": "Copy Paste"
            },
            {
              "disabled": false,
              "actionName": "actionLink",
              "actionTooltip": "Open Link"
            },
            {
              "disabled": false,
              "actionName": "actionHelp",
              "actionTooltip": "Help"
            },
            {
              "disabled": false,
              "actionName": "actionGetParentId",
              "actionTooltip": "Set parent_id"
            },
            {
              "disabled": false,
              "actionName": "actionRotation",
              "actionTooltip": "Rotation"
            }
          ]
        },
        {
          "tabName": "tab_elements",
          "tabLabel": "Elem",
          "tooltip": "List of related elements",
          "tabFunction": null,
          "tabactions": [
            {
              "disabled": false,
              "actionName": "actionEdit",
              "actionTooltip": "Edit"
            },
            {
              "disabled": false,
              "actionName": "actionZoom",
              "actionTooltip": "Zoom In"
            },
            {
              "disabled": false,
              "actionName": "actionCentered",
              "actionTooltip": "Center"
            },
            {
              "disabled": false,
              "actionName": "actionZoomOut",
              "actionTooltip": "Zoom Out"
            },
            {
              "disabled": false,
              "actionName": "actionCatalog",
              "actionTooltip": "Change Catalog"
            },
            {
              "disabled": false,
              "actionName": "actionWorkcat",
              "actionTooltip": "Add Workcat"
            },
            {
              "disabled": false,
              "actionName": "actionCopyPaste",
              "actionTooltip": "Copy Paste"
            },
            {
              "disabled": false,
              "actionName": "actionLink",
              "actionTooltip": "Open Link"
            },
            {
              "disabled": false,
              "actionName": "actionHelp",
              "actionTooltip": "Help"
            },
            {
              "disabled": false,
              "actionName": "actionGetParentId",
              "actionTooltip": "Set parent_id"
            },
            {
              "disabled": false,
              "actionName": "actionRotation",
              "actionTooltip": "Rotation"
            }
          ]
        },
        {
          "tabName": "tab_documents",
          "tabLabel": "Doc",
          "tooltip": "List of documents",
          "tabFunction": null,
          "tabactions": [
            {
              "disabled": false,
              "actionName": "actionEdit",
              "actionTooltip": "Edit"
            },
            {
              "disabled": false,
              "actionName": "actionZoom",
              "actionTooltip": "Zoom In"
            },
            {
              "disabled": false,
              "actionName": "actionCentered",
              "actionTooltip": "Center"
            },
            {
              "disabled": false,
              "actionName": "actionZoomOut",
              "actionTooltip": "Zoom Out"
            },
            {
              "disabled": false,
              "actionName": "actionCatalog",
              "actionTooltip": "Change Catalog"
            },
            {
              "disabled": false,
              "actionName": "actionWorkcat",
              "actionTooltip": "Add Workcat"
            },
            {
              "disabled": false,
              "actionName": "actionCopyPaste",
              "actionTooltip": "Copy Paste"
            },
            {
              "disabled": false,
              "actionName": "actionLink",
              "actionTooltip": "Open Link"
            },
            {
              "disabled": false,
              "actionName": "actionHelp",
              "actionTooltip": "Help"
            },
            {
              "disabled": false,
              "actionName": "actionGetParentId",
              "actionTooltip": "Set parent_id"
            },
            {
              "disabled": false,
              "actionName": "actionRotation",
              "actionTooltip": "Rotation"
            }
          ]
        },
        {
          "tabName": "tab_plan",
          "tabLabel": "Cost",
          "tooltip": "List of costs",
          "tabFunction": null,
          "tabactions": [
            {
              "disabled": false,
              "actionName": "actionEdit",
              "actionTooltip": "Edit"
            },
            {
              "disabled": false,
              "actionName": "actionZoom",
              "actionTooltip": "Zoom In"
            },
            {
              "disabled": false,
              "actionName": "actionCentered",
              "actionTooltip": "Center"
            },
            {
              "disabled": false,
              "actionName": "actionZoomOut",
              "actionTooltip": "Zoom Out"
            },
            {
              "disabled": false,
              "actionName": "actionCatalog",
              "actionTooltip": "Change Catalog"
            },
            {
              "disabled": false,
              "actionName": "actionWorkcat",
              "actionTooltip": "Add Workcat"
            },
            {
              "disabled": false,
              "actionName": "actionCopyPaste",
              "actionTooltip": "Copy Paste"
            },
            {
              "disabled": false,
              "actionName": "actionLink",
              "actionTooltip": "Open Link"
            },
            {
              "disabled": false,
              "actionName": "actionHelp",
              "actionTooltip": "Help"
            },
            {
              "disabled": false,
              "actionName": "actionGetParentId",
              "actionTooltip": "Set parent_id"
            },
            {
              "disabled": false,
              "actionName": "actionRotation",
              "actionTooltip": "Rotation"
            }
          ]
        },
        {
          "tabName": "tab_event",
          "tabLabel": "OM",
          "tooltip": "List of events",
          "tabFunction": null,
          "tabactions": [
            {
              "disabled": false,
              "actionName": "actionEdit",
              "actionTooltip": "Edit"
            },
            {
              "disabled": false,
              "actionName": "actionZoom",
              "actionTooltip": "Zoom In"
            },
            {
              "disabled": false,
              "actionName": "actionCentered",
              "actionTooltip": "Center"
            },
            {
              "disabled": false,
              "actionName": "actionZoomOut",
              "actionTooltip": "Zoom Out"
            },
            {
              "disabled": false,
              "actionName": "actionCatalog",
              "actionTooltip": "Change Catalog"
            },
            {
              "disabled": false,
              "actionName": "actionWorkcat",
              "actionTooltip": "Add Workcat"
            },
            {
              "disabled": false,
              "actionName": "actionCopyPaste",
              "actionTooltip": "Copy Paste"
            },
            {
              "disabled": false,
              "actionName": "actionLink",
              "actionTooltip": "Open Link"
            },
            {
              "disabled": false,
              "actionName": "actionHelp",
              "actionTooltip": "Help"
            },
            {
              "disabled": false,
              "actionName": "actionGetParentId",
              "actionTooltip": "Set parent_id"
            },
            {
              "disabled": false,
              "actionName": "actionRotation",
              "actionTooltip": "Rotation"
            }
          ]
        },
        {
          "tabName": "tab_data",
          "tabLabel": "Data",
          "tooltip": "Data",
          "tabFunction": null,
          "tabactions": [
            {
              "disabled": false,
              "actionName": "actionEdit",
              "actionTooltip": "Edit"
            },
            {
              "disabled": false,
              "actionName": "actionZoom",
              "actionTooltip": "Zoom In"
            },
            {
              "disabled": false,
              "actionName": "actionCentered",
              "actionTooltip": "Center"
            },
            {
              "disabled": false,
              "actionName": "actionZoomOut",
              "actionTooltip": "Zoom Out"
            },
            {
              "disabled": false,
              "actionName": "actionCatalog",
              "actionTooltip": "Change Catalog"
            },
            {
              "disabled": false,
              "actionName": "actionWorkcat",
              "actionTooltip": "Add Workcat"
            },
            {
              "disabled": false,
              "actionName": "actionCopyPaste",
              "actionTooltip": "Copy Paste"
            },
            {
              "disabled": false,
              "actionName": "actionLink",
              "actionTooltip": "Open Link"
            },
            {
              "disabled": false,
              "actionName": "actionHelp",
              "actionTooltip": "Help"
            },
            {
              "disabled": false,
              "actionName": "actionGetParentId",
              "actionTooltip": "Set parent_id"
            },
            {
              "disabled": false,
              "actionName": "actionRotation",
              "actionTooltip": "Rotation"
            }
          ]
        },
        {
          "tabName": "tab_elements",
          "tabLabel": "Elem",
          "tooltip": "List of related elements",
          "tabFunction": null,
          "tabactions": [
            {
              "disabled": false,
              "actionName": "actionEdit",
              "actionTooltip": "Edit"
            },
            {
              "disabled": false,
              "actionName": "actionZoom",
              "actionTooltip": "Zoom In"
            },
            {
              "disabled": false,
              "actionName": "actionCentered",
              "actionTooltip": "Center"
            },
            {
              "disabled": false,
              "actionName": "actionZoomOut",
              "actionTooltip": "Zoom Out"
            },
            {
              "disabled": false,
              "actionName": "actionCatalog",
              "actionTooltip": "Change Catalog"
            },
            {
              "disabled": false,
              "actionName": "actionWorkcat",
              "actionTooltip": "Add Workcat"
            },
            {
              "disabled": false,
              "actionName": "actionCopyPaste",
              "actionTooltip": "Copy Paste"
            },
            {
              "disabled": false,
              "actionName": "actionLink",
              "actionTooltip": "Open Link"
            },
            {
              "disabled": false,
              "actionName": "actionHelp",
              "actionTooltip": "Help"
            },
            {
              "disabled": false,
              "actionName": "actionGetParentId",
              "actionTooltip": "Set parent_id"
            },
            {
              "disabled": false,
              "actionName": "actionRotation",
              "actionTooltip": "Rotation"
            }
          ]
        },
        {
          "tabName": "tab_documents",
          "tabLabel": "Doc",
          "tooltip": "List of documents",
          "tabFunction": null,
          "tabactions": [
            {
              "disabled": false,
              "actionName": "actionEdit",
              "actionTooltip": "Edit"
            },
            {
              "disabled": false,
              "actionName": "actionZoom",
              "actionTooltip": "Zoom In"
            },
            {
              "disabled": false,
              "actionName": "actionCentered",
              "actionTooltip": "Center"
            },
            {
              "disabled": false,
              "actionName": "actionZoomOut",
              "actionTooltip": "Zoom Out"
            },
            {
              "disabled": false,
              "actionName": "actionCatalog",
              "actionTooltip": "Change Catalog"
            },
            {
              "disabled": false,
              "actionName": "actionWorkcat",
              "actionTooltip": "Add Workcat"
            },
            {
              "disabled": false,
              "actionName": "actionCopyPaste",
              "actionTooltip": "Copy Paste"
            },
            {
              "disabled": false,
              "actionName": "actionLink",
              "actionTooltip": "Open Link"
            },
            {
              "disabled": false,
              "actionName": "actionHelp",
              "actionTooltip": "Help"
            },
            {
              "disabled": false,
              "actionName": "actionGetParentId",
              "actionTooltip": "Set parent_id"
            },
            {
              "disabled": false,
              "actionName": "actionRotation",
              "actionTooltip": "Rotation"
            }
          ]
        },
        {
          "tabName": "tab_plan",
          "tabLabel": "Cost",
          "tooltip": "List of costs",
          "tabFunction": null,
          "tabactions": [
            {
              "disabled": false,
              "actionName": "actionEdit",
              "actionTooltip": "Edit"
            },
            {
              "disabled": false,
              "actionName": "actionZoom",
              "actionTooltip": "Zoom In"
            },
            {
              "disabled": false,
              "actionName": "actionCentered",
              "actionTooltip": "Center"
            },
            {
              "disabled": false,
              "actionName": "actionZoomOut",
              "actionTooltip": "Zoom Out"
            },
            {
              "disabled": false,
              "actionName": "actionCatalog",
              "actionTooltip": "Change Catalog"
            },
            {
              "disabled": false,
              "actionName": "actionWorkcat",
              "actionTooltip": "Add Workcat"
            },
            {
              "disabled": false,
              "actionName": "actionCopyPaste",
              "actionTooltip": "Copy Paste"
            },
            {
              "disabled": false,
              "actionName": "actionLink",
              "actionTooltip": "Open Link"
            },
            {
              "disabled": false,
              "actionName": "actionHelp",
              "actionTooltip": "Help"
            },
            {
              "disabled": false,
              "actionName": "actionGetParentId",
              "actionTooltip": "Set parent_id"
            },
            {
              "disabled": false,
              "actionName": "actionRotation",
              "actionTooltip": "Rotation"
            }
          ]
        },
        {
          "tabName": "tab_event",
          "tabLabel": "OM",
          "tooltip": "List of events",
          "tabFunction": null,
          "tabactions": [
            {
              "disabled": false,
              "actionName": "actionEdit",
              "actionTooltip": "Edit"
            },
            {
              "disabled": false,
              "actionName": "actionZoom",
              "actionTooltip": "Zoom In"
            },
            {
              "disabled": false,
              "actionName": "actionCentered",
              "actionTooltip": "Center"
            },
            {
              "disabled": false,
              "actionName": "actionZoomOut",
              "actionTooltip": "Zoom Out"
            },
            {
              "disabled": false,
              "actionName": "actionCatalog",
              "actionTooltip": "Change Catalog"
            },
            {
              "disabled": false,
              "actionName": "actionWorkcat",
              "actionTooltip": "Add Workcat"
            },
            {
              "disabled": false,
              "actionName": "actionCopyPaste",
              "actionTooltip": "Copy Paste"
            },
            {
              "disabled": false,
              "actionName": "actionLink",
              "actionTooltip": "Open Link"
            },
            {
              "disabled": false,
              "actionName": "actionHelp",
              "actionTooltip": "Help"
            },
            {
              "disabled": false,
              "actionName": "actionGetParentId",
              "actionTooltip": "Set parent_id"
            },
            {
              "disabled": false,
              "actionName": "actionRotation",
              "actionTooltip": "Rotation"
            }
          ]
        },
        {
          "tabName": "tab_data",
          "tabLabel": "Data",
          "tooltip": "Data",
          "tabFunction": null,
          "tabactions": [
            {
              "disabled": false,
              "actionName": "actionEdit",
              "actionTooltip": "Edit"
            },
            {
              "disabled": false,
              "actionName": "actionZoom",
              "actionTooltip": "Zoom In"
            },
            {
              "disabled": false,
              "actionName": "actionCentered",
              "actionTooltip": "Center"
            },
            {
              "disabled": false,
              "actionName": "actionZoomOut",
              "actionTooltip": "Zoom Out"
            },
            {
              "disabled": false,
              "actionName": "actionCatalog",
              "actionTooltip": "Change Catalog"
            },
            {
              "disabled": false,
              "actionName": "actionWorkcat",
              "actionTooltip": "Add Workcat"
            },
            {
              "disabled": false,
              "actionName": "actionCopyPaste",
              "actionTooltip": "Copy Paste"
            },
            {
              "disabled": false,
              "actionName": "actionLink",
              "actionTooltip": "Open Link"
            },
            {
              "disabled": false,
              "actionName": "actionHelp",
              "actionTooltip": "Help"
            },
            {
              "disabled": false,
              "actionName": "actionGetParentId",
              "actionTooltip": "Set parent_id"
            },
            {
              "disabled": false,
              "actionName": "actionRotation",
              "actionTooltip": "Rotation"
            }
          ]
        },
        {
          "tabName": "tab_elements",
          "tabLabel": "Elem",
          "tooltip": "List of related elements",
          "tabFunction": null,
          "tabactions": [
            {
              "disabled": false,
              "actionName": "actionEdit",
              "actionTooltip": "Edit"
            },
            {
              "disabled": false,
              "actionName": "actionZoom",
              "actionTooltip": "Zoom In"
            },
            {
              "disabled": false,
              "actionName": "actionCentered",
              "actionTooltip": "Center"
            },
            {
              "disabled": false,
              "actionName": "actionZoomOut",
              "actionTooltip": "Zoom Out"
            },
            {
              "disabled": false,
              "actionName": "actionCatalog",
              "actionTooltip": "Change Catalog"
            },
            {
              "disabled": false,
              "actionName": "actionWorkcat",
              "actionTooltip": "Add Workcat"
            },
            {
              "disabled": false,
              "actionName": "actionCopyPaste",
              "actionTooltip": "Copy Paste"
            },
            {
              "disabled": false,
              "actionName": "actionLink",
              "actionTooltip": "Open Link"
            },
            {
              "disabled": false,
              "actionName": "actionHelp",
              "actionTooltip": "Help"
            },
            {
              "disabled": false,
              "actionName": "actionGetParentId",
              "actionTooltip": "Set parent_id"
            },
            {
              "disabled": false,
              "actionName": "actionRotation",
              "actionTooltip": "Rotation"
            }
          ]
        },
        {
          "tabName": "tab_documents",
          "tabLabel": "Doc",
          "tooltip": "List of documents",
          "tabFunction": null,
          "tabactions": [
            {
              "disabled": false,
              "actionName": "actionEdit",
              "actionTooltip": "Edit"
            },
            {
              "disabled": false,
              "actionName": "actionZoom",
              "actionTooltip": "Zoom In"
            },
            {
              "disabled": false,
              "actionName": "actionCentered",
              "actionTooltip": "Center"
            },
            {
              "disabled": false,
              "actionName": "actionZoomOut",
              "actionTooltip": "Zoom Out"
            },
            {
              "disabled": false,
              "actionName": "actionCatalog",
              "actionTooltip": "Change Catalog"
            },
            {
              "disabled": false,
              "actionName": "actionWorkcat",
              "actionTooltip": "Add Workcat"
            },
            {
              "disabled": false,
              "actionName": "actionCopyPaste",
              "actionTooltip": "Copy Paste"
            },
            {
              "disabled": false,
              "actionName": "actionLink",
              "actionTooltip": "Open Link"
            },
            {
              "disabled": false,
              "actionName": "actionHelp",
              "actionTooltip": "Help"
            },
            {
              "disabled": false,
              "actionName": "actionGetParentId",
              "actionTooltip": "Set parent_id"
            },
            {
              "disabled": false,
              "actionName": "actionRotation",
              "actionTooltip": "Rotation"
            }
          ]
        },
        {
          "tabName": "tab_plan",
          "tabLabel": "Cost",
          "tooltip": "List of costs",
          "tabFunction": null,
          "tabactions": [
            {
              "disabled": false,
              "actionName": "actionEdit",
              "actionTooltip": "Edit"
            },
            {
              "disabled": false,
              "actionName": "actionZoom",
              "actionTooltip": "Zoom In"
            },
            {
              "disabled": false,
              "actionName": "actionCentered",
              "actionTooltip": "Center"
            },
            {
              "disabled": false,
              "actionName": "actionZoomOut",
              "actionTooltip": "Zoom Out"
            },
            {
              "disabled": false,
              "actionName": "actionCatalog",
              "actionTooltip": "Change Catalog"
            },
            {
              "disabled": false,
              "actionName": "actionWorkcat",
              "actionTooltip": "Add Workcat"
            },
            {
              "disabled": false,
              "actionName": "actionCopyPaste",
              "actionTooltip": "Copy Paste"
            },
            {
              "disabled": false,
              "actionName": "actionLink",
              "actionTooltip": "Open Link"
            },
            {
              "disabled": false,
              "actionName": "actionHelp",
              "actionTooltip": "Help"
            },
            {
              "disabled": false,
              "actionName": "actionGetParentId",
              "actionTooltip": "Set parent_id"
            },
            {
              "disabled": false,
              "actionName": "actionRotation",
              "actionTooltip": "Rotation"
            }
          ]
        },
        {
          "tabName": "tab_event",
          "tabLabel": "OM",
          "tooltip": "List of events",
          "tabFunction": null,
          "tabactions": [
            {
              "disabled": false,
              "actionName": "actionEdit",
              "actionTooltip": "Edit"
            },
            {
              "disabled": false,
              "actionName": "actionZoom",
              "actionTooltip": "Zoom In"
            },
            {
              "disabled": false,
              "actionName": "actionCentered",
              "actionTooltip": "Center"
            },
            {
              "disabled": false,
              "actionName": "actionZoomOut",
              "actionTooltip": "Zoom Out"
            },
            {
              "disabled": false,
              "actionName": "actionCatalog",
              "actionTooltip": "Change Catalog"
            },
            {
              "disabled": false,
              "actionName": "actionWorkcat",
              "actionTooltip": "Add Workcat"
            },
            {
              "disabled": false,
              "actionName": "actionCopyPaste",
              "actionTooltip": "Copy Paste"
            },
            {
              "disabled": false,
              "actionName": "actionLink",
              "actionTooltip": "Open Link"
            },
            {
              "disabled": false,
              "actionName": "actionHelp",
              "actionTooltip": "Help"
            },
            {
              "disabled": false,
              "actionName": "actionGetParentId",
              "actionTooltip": "Set parent_id"
            },
            {
              "disabled": false,
              "actionName": "actionRotation",
              "actionTooltip": "Rotation"
            }
          ]
        },
        {
          "tabName": "tab_data",
          "tabLabel": "Data",
          "tooltip": "Data",
          "tabFunction": null,
          "tabactions": [
            {
              "disabled": false,
              "actionName": "actionEdit",
              "actionTooltip": "Edit"
            },
            {
              "disabled": false,
              "actionName": "actionZoom",
              "actionTooltip": "Zoom In"
            },
            {
              "disabled": false,
              "actionName": "actionCentered",
              "actionTooltip": "Center"
            },
            {
              "disabled": false,
              "actionName": "actionZoomOut",
              "actionTooltip": "Zoom Out"
            },
            {
              "disabled": false,
              "actionName": "actionCatalog",
              "actionTooltip": "Change Catalog"
            },
            {
              "disabled": false,
              "actionName": "actionWorkcat",
              "actionTooltip": "Add Workcat"
            },
            {
              "disabled": false,
              "actionName": "actionCopyPaste",
              "actionTooltip": "Copy Paste"
            },
            {
              "disabled": false,
              "actionName": "actionLink",
              "actionTooltip": "Open Link"
            },
            {
              "disabled": false,
              "actionName": "actionHelp",
              "actionTooltip": "Help"
            },
            {
              "disabled": false,
              "actionName": "actionGetParentId",
              "actionTooltip": "Set parent_id"
            },
            {
              "disabled": false,
              "actionName": "actionRotation",
              "actionTooltip": "Rotation"
            }
          ]
        },
        {
          "tabName": "tab_elements",
          "tabLabel": "Elem",
          "tooltip": "List of related elements",
          "tabFunction": null,
          "tabactions": [
            {
              "disabled": false,
              "actionName": "actionEdit",
              "actionTooltip": "Edit"
            },
            {
              "disabled": false,
              "actionName": "actionZoom",
              "actionTooltip": "Zoom In"
            },
            {
              "disabled": false,
              "actionName": "actionCentered",
              "actionTooltip": "Center"
            },
            {
              "disabled": false,
              "actionName": "actionZoomOut",
              "actionTooltip": "Zoom Out"
            },
            {
              "disabled": false,
              "actionName": "actionCatalog",
              "actionTooltip": "Change Catalog"
            },
            {
              "disabled": false,
              "actionName": "actionWorkcat",
              "actionTooltip": "Add Workcat"
            },
            {
              "disabled": false,
              "actionName": "actionCopyPaste",
              "actionTooltip": "Copy Paste"
            },
            {
              "disabled": false,
              "actionName": "actionLink",
              "actionTooltip": "Open Link"
            },
            {
              "disabled": false,
              "actionName": "actionHelp",
              "actionTooltip": "Help"
            },
            {
              "disabled": false,
              "actionName": "actionGetParentId",
              "actionTooltip": "Set parent_id"
            },
            {
              "disabled": false,
              "actionName": "actionRotation",
              "actionTooltip": "Rotation"
            }
          ]
        },
        {
          "tabName": "tab_documents",
          "tabLabel": "Doc",
          "tooltip": "List of documents",
          "tabFunction": null,
          "tabactions": [
            {
              "disabled": false,
              "actionName": "actionEdit",
              "actionTooltip": "Edit"
            },
            {
              "disabled": false,
              "actionName": "actionZoom",
              "actionTooltip": "Zoom In"
            },
            {
              "disabled": false,
              "actionName": "actionCentered",
              "actionTooltip": "Center"
            },
            {
              "disabled": false,
              "actionName": "actionZoomOut",
              "actionTooltip": "Zoom Out"
            },
            {
              "disabled": false,
              "actionName": "actionCatalog",
              "actionTooltip": "Change Catalog"
            },
            {
              "disabled": false,
              "actionName": "actionWorkcat",
              "actionTooltip": "Add Workcat"
            },
            {
              "disabled": false,
              "actionName": "actionCopyPaste",
              "actionTooltip": "Copy Paste"
            },
            {
              "disabled": false,
              "actionName": "actionLink",
              "actionTooltip": "Open Link"
            },
            {
              "disabled": false,
              "actionName": "actionHelp",
              "actionTooltip": "Help"
            },
            {
              "disabled": false,
              "actionName": "actionGetParentId",
              "actionTooltip": "Set parent_id"
            },
            {
              "disabled": false,
              "actionName": "actionRotation",
              "actionTooltip": "Rotation"
            }
          ]
        },
        {
          "tabName": "tab_plan",
          "tabLabel": "Cost",
          "tooltip": "List of costs",
          "tabFunction": null,
          "tabactions": [
            {
              "disabled": false,
              "actionName": "actionEdit",
              "actionTooltip": "Edit"
            },
            {
              "disabled": false,
              "actionName": "actionZoom",
              "actionTooltip": "Zoom In"
            },
            {
              "disabled": false,
              "actionName": "actionCentered",
              "actionTooltip": "Center"
            },
            {
              "disabled": false,
              "actionName": "actionZoomOut",
              "actionTooltip": "Zoom Out"
            },
            {
              "disabled": false,
              "actionName": "actionCatalog",
              "actionTooltip": "Change Catalog"
            },
            {
              "disabled": false,
              "actionName": "actionWorkcat",
              "actionTooltip": "Add Workcat"
            },
            {
              "disabled": false,
              "actionName": "actionCopyPaste",
              "actionTooltip": "Copy Paste"
            },
            {
              "disabled": false,
              "actionName": "actionLink",
              "actionTooltip": "Open Link"
            },
            {
              "disabled": false,
              "actionName": "actionHelp",
              "actionTooltip": "Help"
            },
            {
              "disabled": false,
              "actionName": "actionGetParentId",
              "actionTooltip": "Set parent_id"
            },
            {
              "disabled": false,
              "actionName": "actionRotation",
              "actionTooltip": "Rotation"
            }
          ]
        }
      ]
    },
    "feature": {
      "permissions": {
        "status": "Accepted",
        "version": {
          "value": "3.5.003"
        },
        "tableName": "v_edit_inp_junction",
        "isEditable": true,
        "permissions": [
          {
            "privilege_type": "INSERT"
          }
        ]
      },
      "tableName": "v_edit_inp_junction",
      "idName": "node_id",
      "id": "1054",
      "featureType": "node",
      "childType": "",
      "tableParent": "v_edit_node",
      "schemaName": "ws_sample35",
      "geometry": {
        "st_astext": "POINT(419386.275284786 4576395.9021869)"
      },
      "zoomCanvasMargin": {
        "mts": "50"
      },
      "vdefaultValues": {}
    },
    "data": {
      "linkPath": {},
      "editable": true,
      "parentFields": [
        "node_id",
        "code",
        "elevation",
        "depth",
        "node_type",
        "sys_type",
        "nodecat_id",
        "cat_matcat_id",
        "cat_pnom",
        "cat_dnom",
        "epa_type",
        "expl_id",
        "macroexpl_id",
        "sector_id",
        "sector_name",
        "macrosector_id",
        "arc_id",
        "parent_id",
        "state",
        "state_type",
        "annotation",
        "observ",
        "comment",
        "minsector_id",
        "dma_id",
        "dma_name",
        "macrodma_id",
        "presszone_id",
        "presszone_name",
        "staticpressure",
        "dqa_id",
        "dqa_name",
        "macrodqa_id",
        "soilcat_id",
        "function_type",
        "category_type",
        "fluid_type",
        "location_type",
        "workcat_id",
        "workcat_id_end",
        "builtdate",
        "enddate",
        "buildercat_id",
        "ownercat_id",
        "muni_id",
        "postcode",
        "district_id",
        "streetname",
        "postnumber",
        "postcomplement",
        "streetname2",
        "postnumber2",
        "postcomplement2",
        "descript",
        "svg",
        "rotation",
        "link",
        "verified",
        "undelete",
        "label",
        "label_x",
        "label_y",
        "label_rotation",
        "publish",
        "inventory",
        "hemisphere",
        "num_value",
        "nodetype_id",
        "tstamp",
        "insert_user",
        "lastupdate",
        "lastupdate_user",
        "the_geom",
        "adate",
        "adescript",
        "accessibility",
        "dma_style",
        "presszone_style",
        "closed_valve",
        "broken_valve",
        "workcat_id_plan"
      ],
      "fields": [
        {
          "label": "sector_id",
          "columnname": "sector_id",
          "column_id": "sector_id",
          "widgetname": "data_sector_id",
          "widgettype": "combo",
          "widgetfunction": null,
          "widgetaction": null,
          "updateaction": null,
          "changeaction": null,
          "hidden": false,
          "widgetdim": null,
          "datatype": "integer",
          "tooltip": "Sector identifier.",
          "placeholder": "Ex.:sector_id",
          "iseditable": true,
          "orderby": 1,
          "layoutname": "lyt_bot_1",
          "layoutorder": 1,
          "isparent": false,
          "ismandatory": false,
          "linkedaction": null,
          "isautoupdate": false,
          "stylesheet": {
            "label": "color:red; font-weight:bold"
          },
          "widgetcontrols": null,
          "comboIds": [
            "0",
            "1",
            "2",
            "3",
            "4",
            "5",
            "11"
          ],
          "comboNames": [
            "Undefined",
            "sector1-1s",
            "sector1-2s",
            "sector1-1d",
            "sector2-1s",
            "sector2-1d",
            "Conflict mapzone"
          ],
          "selectedId": "3"
        },
        {
          "label": "state",
          "columnname": "state",
          "column_id": "state",
          "widgetname": "data_state",
          "widgettype": "combo",
          "widgetfunction": null,
          "widgetaction": null,
          "updateaction": null,
          "changeaction": null,
          "hidden": false,
          "widgetdim": null,
          "datatype": "integer",
          "tooltip": "state",
          "placeholder": "Ex.:state",
          "iseditable": true,
          "orderby": 2,
          "layoutname": "lyt_bot_1",
          "layoutorder": 8,
          "isparent": false,
          "ismandatory": false,
          "linkedaction": null,
          "isautoupdate": false,
          "stylesheet": null,
          "widgetcontrols": null,
          "comboIds": [
            "0",
            "1",
            "2"
          ],
          "comboNames": [
            "OBSOLETE",
            "OPERATIVE",
            "PLANIFIED"
          ],
          "selectedId": "1"
        },
        {
          "label": "State type",
          "columnname": "state_type",
          "column_id": "state_type",
          "widgetname": "data_state_type",
          "widgettype": "combo",
          "widgetfunction": null,
          "widgetaction": null,
          "updateaction": null,
          "changeaction": null,
          "hidden": false,
          "widgetdim": null,
          "datatype": "integer",
          "tooltip": null,
          "placeholder": "State type",
          "iseditable": true,
          "orderby": 3,
          "layoutname": "lyt_bot_1",
          "layoutorder": 9,
          "isparent": false,
          "ismandatory": false,
          "linkedaction": null,
          "isautoupdate": false,
          "stylesheet": null,
          "widgetcontrols": null,
          "comboIds": [
            "2",
            "5"
          ],
          "comboNames": [
            "OPERATIVE",
            "PROVISIONAL"
          ],
          "selectedId": "2"
        },
        {
          "label": "node_id",
          "columnname": "node_id",
          "column_id": "node_id",
          "widgetname": "data_node_id",
          "widgettype": "text",
          "widgetfunction": null,
          "widgetaction": null,
          "updateaction": null,
          "changeaction": null,
          "hidden": false,
          "widgetdim": null,
          "datatype": "string",
          "tooltip": "Node identifier.",
          "placeholder": "Ex.:node_id",
          "iseditable": false,
          "orderby": 4,
          "layoutname": "lyt_data_1",
          "layoutorder": 1,
          "isparent": false,
          "ismandatory": false,
          "linkedaction": null,
          "isautoupdate": false,
          "stylesheet": null,
          "widgetcontrols": {
            "setQgisMultiline": false
          },
          "value": "1054"
        },
        {
          "label": "Dma",
          "columnname": "dma_id",
          "column_id": "dma_id",
          "widgetname": "data_dma_id",
          "widgettype": "combo",
          "widgetfunction": null,
          "widgetaction": null,
          "updateaction": null,
          "changeaction": null,
          "hidden": false,
          "widgetdim": null,
          "datatype": "integer",
          "tooltip": "dma_id - Identificador de la dma a la que pertenece el elemento. Si no se modifica la configuración, el programa la selecciona automáticamente en función de la geometría",
          "placeholder": "Dma",
          "iseditable": true,
          "orderby": 5,
          "layoutname": "lyt_data_1",
          "layoutorder": 2,
          "isparent": false,
          "ismandatory": false,
          "linkedaction": null,
          "isautoupdate": false,
          "stylesheet": null,
          "widgetcontrols": null,
          "comboIds": [
            "0",
            "1",
            "2",
            "3",
            "4",
            "5",
            "11",
            "12"
          ],
          "comboNames": [
            "Undefined",
            "dma1-1d",
            "dma1-2d",
            "dma2-1d",
            "source-1",
            "source-2",
            "Conflict mapzone",
            "Conflict mapzone"
          ],
          "selectedId": "2"
        },
        {
          "label": "elevation",
          "columnname": "elevation",
          "column_id": "elevation",
          "widgetname": "data_elevation",
          "widgettype": "text",
          "widgetfunction": null,
          "widgetaction": null,
          "updateaction": null,
          "changeaction": null,
          "hidden": false,
          "widgetdim": null,
          "datatype": "double",
          "tooltip": "Elevation in ft or m.",
          "placeholder": "Ex.:elevation",
          "iseditable": true,
          "orderby": 6,
          "layoutname": "lyt_data_1",
          "layoutorder": 2,
          "isparent": false,
          "ismandatory": false,
          "linkedaction": null,
          "isautoupdate": false,
          "stylesheet": null,
          "widgetcontrols": {
            "setQgisMultiline": false
          },
          "value": "28.3616"
        },
        {
          "label": "depth",
          "columnname": "depth",
          "column_id": "depth",
          "widgetname": "data_depth",
          "widgettype": "text",
          "widgetfunction": null,
          "widgetaction": null,
          "updateaction": null,
          "changeaction": null,
          "hidden": false,
          "widgetdim": null,
          "datatype": "double",
          "tooltip": "depth",
          "placeholder": "Ex.:depth",
          "iseditable": true,
          "orderby": 7,
          "layoutname": "lyt_data_1",
          "layoutorder": 3,
          "isparent": false,
          "ismandatory": false,
          "linkedaction": null,
          "isautoupdate": false,
          "stylesheet": null,
          "widgetcontrols": {
            "setQgisMultiline": false
          },
          "value": "0.0000"
        },
        {
          "label": "nodecat_id",
          "columnname": "nodecat_id",
          "column_id": "nodecat_id",
          "widgetname": "data_nodecat_id",
          "widgettype": "combo",
          "widgetfunction": null,
          "widgetaction": null,
          "updateaction": null,
          "changeaction": null,
          "hidden": false,
          "widgetdim": null,
          "datatype": "string",
          "tooltip": "nodecat_id",
          "placeholder": "Ex.:nodecat_id",
          "iseditable": true,
          "orderby": 8,
          "layoutname": "lyt_data_1",
          "layoutorder": 4,
          "isparent": false,
          "ismandatory": false,
          "linkedaction": null,
          "isautoupdate": false,
          "stylesheet": null,
          "widgetcontrols": null,
          "comboIds": [
            "AIR VALVE DN50",
            "CHK-VALVE100-PN16",
            "CHK-VALVE150-PN16",
            "CHK-VALVE200-PN16",
            "CHK-VALVE300-PN16",
            "CHK-VALVE63-PN16",
            "CHK-VALVE90-PN16",
            "CURVE30DN110 PVCPN16",
            "CURVE45DN110 PVCPN16",
            "ENDLINE DN150",
            "ENDLINE DN63",
            "ENDLINE DN90",
            "ETAP",
            "EXPANTANK",
            "FILTER-01-DN200",
            "FILTER-02-DN150",
            "FLEXUNION",
            "FLOWMETER-01-DN200",
            "FLOWMETER-02-DN110",
            "GREENVALVEDN110 PN16",
            "GREENVALVEDN50 PN16",
            "GREENVALVEDN63 PN16",
            "HYDRANT 1X110",
            "HYDRANT 1X110-2X63",
            "JUNCTION CHNGMAT",
            "JUNCTION DN110",
            "JUNCTION DN160",
            "JUNCTION DN200",
            "JUNCTION DN63",
            "JUNCTION DN90",
            "MANHOLE",
            "NETELEMENT",
            "NETSAMPLEPOINT",
            "OUTFALL VALVE-DN150",
            "PRESMETER",
            "PRESMETER-110-PN16",
            "PRESMETER-63-PN16",
            "PRV-VALVE100-PN6/16",
            "PRV-VALVE150-PN6/16",
            "PRV-VALVE200-PN6/16",
            "PUMP-01",
            "PUMP-02",
            "REDUC_110-63 PN16",
            "REDUC_110-90 PN16",
            "REDUC_160-110 PN16",
            "REDUC_160-90 PN16",
            "REDUC_200-110 PN16",
            "REGISTER",
            "SHTFF-VALVE110-PN16",
            "SHTFF-VALVE160-PN16",
            "SHTFF-VALVEN63 PN16",
            "SOURCE-01",
            "TANK_01",
            "TDN110-110 PN16",
            "TDN110-63 PN16",
            "TDN110-90-63 PN16",
            "TDN110-90 PN16",
            "TDN160-110-63 PN16",
            "TDN160-110 PN16",
            "TDN160-160 PN16",
            "TDN160-63 PN16",
            "TDN200-160 PN16",
            "TDN63-63-110 PN16",
            "TDN63-63 PN16",
            "WATER-CONNECTION",
            "WATERWELL-01",
            "XDN110-90 PN16",
            "XDN110 PN16"
          ],
          "comboNames": [
            "AIR VALVE DN50",
            "CHK-VALVE100-PN16",
            "CHK-VALVE150-PN16",
            "CHK-VALVE200-PN16",
            "CHK-VALVE300-PN16",
            "CHK-VALVE63-PN16",
            "CHK-VALVE90-PN16",
            "CURVE30DN110 PVCPN16",
            "CURVE45DN110 PVCPN16",
            "ENDLINE DN150",
            "ENDLINE DN63",
            "ENDLINE DN90",
            "ETAP",
            "EXPANTANK",
            "FILTER-01-DN200",
            "FILTER-02-DN150",
            "FLEXUNION",
            "FLOWMETER-01-DN200",
            "FLOWMETER-02-DN110",
            "GREENVALVEDN110 PN16",
            "GREENVALVEDN50 PN16",
            "GREENVALVEDN63 PN16",
            "HYDRANT 1X110",
            "HYDRANT 1X110-2X63",
            "JUNCTION CHNGMAT",
            "JUNCTION DN110",
            "JUNCTION DN160",
            "JUNCTION DN200",
            "JUNCTION DN63",
            "JUNCTION DN90",
            "MANHOLE",
            "NETELEMENT",
            "NETSAMPLEPOINT",
            "OUTFALL VALVE-DN150",
            "PRESMETER",
            "PRESMETER-110-PN16",
            "PRESMETER-63-PN16",
            "PRV-VALVE100-PN6/16",
            "PRV-VALVE150-PN6/16",
            "PRV-VALVE200-PN6/16",
            "PUMP-01",
            "PUMP-02",
            "REDUC_110-63 PN16",
            "REDUC_110-90 PN16",
            "REDUC_160-110 PN16",
            "REDUC_160-90 PN16",
            "REDUC_200-110 PN16",
            "REGISTER",
            "SHTFF-VALVE110-PN16",
            "SHTFF-VALVE160-PN16",
            "SHTFF-VALVEN63 PN16",
            "SOURCE-01",
            "TANK_01",
            "TDN110-110 PN16",
            "TDN110-63 PN16",
            "TDN110-90-63 PN16",
            "TDN110-90 PN16",
            "TDN160-110-63 PN16",
            "TDN160-110 PN16",
            "TDN160-160 PN16",
            "TDN160-63 PN16",
            "TDN200-160 PN16",
            "TDN63-63-110 PN16",
            "TDN63-63 PN16",
            "WATER-CONNECTION",
            "WATERWELL-01",
            "XDN110-90 PN16",
            "XDN110 PN16"
          ],
          "selectedId": "HYDRANT 1X110"
        },
        {
          "label": "demand",
          "columnname": "demand",
          "column_id": "demand",
          "widgetname": "data_demand",
          "widgettype": "text",
          "widgetfunction": null,
          "widgetaction": null,
          "updateaction": null,
          "changeaction": null,
          "hidden": false,
          "widgetdim": null,
          "datatype": "double",
          "tooltip": "The spot elevation junction. (ft or m).",
          "placeholder": "Ex.:demand",
          "iseditable": true,
          "orderby": 9,
          "layoutname": "lyt_data_1",
          "layoutorder": 12,
          "isparent": false,
          "ismandatory": false,
          "linkedaction": null,
          "isautoupdate": false,
          "stylesheet": null,
          "widgetcontrols": {
            "setQgisMultiline": false
          },
          "value": "0.000000"
        },
        {
          "label": "pattern_id",
          "columnname": "pattern_id",
          "column_id": "pattern_id",
          "widgetname": "data_pattern_id",
          "widgettype": "combo",
          "widgetfunction": null,
          "widgetaction": null,
          "updateaction": null,
          "changeaction": null,
          "hidden": false,
          "widgetdim": null,
          "datatype": "string",
          "tooltip": "Time pattern identifier.",
          "placeholder": "Ex.:pattern_id",
          "iseditable": true,
          "orderby": 10,
          "layoutname": "lyt_data_1",
          "layoutorder": 13,
          "isparent": false,
          "ismandatory": false,
          "linkedaction": null,
          "isautoupdate": false,
          "stylesheet": null,
          "widgetcontrols": null,
          "comboIds": [
            "",
            "dma01_estimated",
            "dma01_period05",
            "dma01_period06",
            "dma01_period07",
            "dma02_estimated",
            "dma02_period05",
            "dma02_period06",
            "dma02_period07",
            "dma03_estimated",
            "dma03_period05",
            "dma03_period06",
            "dma03_period07",
            "pattern_01",
            "pattern_02",
            "pattern_03",
            "pattern_hydrant"
          ],
          "comboNames": [
            "",
            "dma01_estimated",
            "dma01_period05",
            "dma01_period06",
            "dma01_period07",
            "dma02_estimated",
            "dma02_period05",
            "dma02_period06",
            "dma02_period07",
            "dma03_estimated",
            "dma03_period05",
            "dma03_period06",
            "dma03_period07",
            "pattern_01",
            "pattern_02",
            "pattern_03",
            "pattern_hydrant"
          ],
          "selectedId": "pattern_02"
        },
        {
          "label": "Exploitation",
          "columnname": "expl_id",
          "column_id": "expl_id",
          "widgetname": "data_expl_id",
          "widgettype": "combo",
          "widgetfunction": null,
          "widgetaction": null,
          "updateaction": null,
          "changeaction": null,
          "hidden": false,
          "widgetdim": null,
          "datatype": "integer",
          "tooltip": null,
          "placeholder": "Exploitation",
          "iseditable": true,
          "orderby": 11,
          "layoutname": "lyt_data_2",
          "layoutorder": 33,
          "isparent": false,
          "ismandatory": false,
          "linkedaction": null,
          "isautoupdate": false,
          "stylesheet": {
            "label": "color:red; font-weight:bold"
          },
          "widgetcontrols": null,
          "comboIds": [
            "1",
            "2",
            "0"
          ],
          "comboNames": [
            "expl_01",
            "expl_02",
            "Undefined"
          ],
          "selectedId": ""
        },
        {
          "label": "annotation",
          "columnname": "annotation",
          "column_id": "annotation",
          "widgetname": "data_annotation",
          "widgettype": "text",
          "widgetfunction": null,
          "widgetaction": null,
          "updateaction": null,
          "changeaction": null,
          "hidden": false,
          "widgetdim": null,
          "datatype": "string",
          "tooltip": "annotation",
          "placeholder": "Ex.:annotation",
          "iseditable": true,
          "orderby": 12,
          "layoutname": "lyt_data_3",
          "layoutorder": 14,
          "isparent": false,
          "ismandatory": false,
          "linkedaction": null,
          "isautoupdate": false,
          "stylesheet": null,
          "widgetcontrols": {
            "setQgisMultiline": false
          },
          "value": ""
        }
      ]
    },
    "returnManager": {
      "style": {
        "ruberband": {
          "width": 3,
          "color": [
            255,
            0,
            0
          ],
          "transparency": 0.5
        }
      }
    }
  }
}
```