***
## Description
Get toolbox dialog and function list for current user

## Input example
```TSQL
SELECT gw_fct_gettoolbox($${
"client":{"device":4, "infoType":1, "lang":"ES"},
"data":{"isToolbox":false, "filterText":"Import inp epanet file"}}$$)
```

## Output example
```yaml
{
  "status": "Accepted",
  "message": {
    "level": 1,
    "text": "Process done successfully"
  },
  "version": {
    "value": "3.4.019"
  },
  "body": {
    "form": {},
    "feature": {},
    "data": {
      "fields": {
        "om": [],
        "edit": [],
        "epa": [],
        "master": [],
        "admin": []
      }
    }
  }
}

```