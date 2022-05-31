***
## Description
Start current mincut and return dialog and values

## Input example
```TSQL
SELECT gw_fct_setmincut_start($${
"client":{"device":4, "infoType":1, "lang":"ES", "cur_user":"test_user"}, "form":{}, 
"feature":{}, 
"data":{"mincut_id":78, "device":3}}$$);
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
  "apiVersion": {
    "value": "3.4.034"
  },
  "infoMessage": "Mincut have been done succesfully",
  "visibleLayers": {},
  "geometry": {
    "st_astext": "{}"
  },
  "mincut_id": 85
}
```