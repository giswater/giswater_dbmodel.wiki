***
## Description
Get information about current user permissions

## Input example
```TSQL
SELECT gw_fct_getpermissions($${"tableName":"v_arc_pipe"}$$::json)
```

## Output example
```json
{
  "status": "Accepted",
  "version": {
    "value": "3.4.019"
  },
  "tableName": "v_arc_pipe",
  "isEditable": false,
  "permissions": {}
}
```