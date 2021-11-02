***
## Description
Set delete row for given primary key and tablename

## Input example
```TSQL
SELECT gw_fct_setdelete('{"client":{"device":4, "infoType":1, "lang":"ES"},
"feature":{"featureType":"visit", "tableName":"om_visit", "id":13, "idName": "id"}}')
```

## Output example
```yaml
{
  "status": "Accepted",
  "message": {
    "status": "Accepted",
    "message": {
      "level": 3,
      "text": "Message passed successfully"
    },
    "version": "3.5.003",
    "body": {
      "form": {},
      "data": {
        "info": {
          "level": 3,
          "status": "Accepted",
          "message": "Function: gw_fct_setdelete - sucessfully deleted. HINT: None."
        }
      }
    }
  },
  "version": {
    "value": "3.5.003"
  },
  "body": {
    "feature": {
      "tableName": "om_visit",
      "id": "13"
    }
  }
}
```