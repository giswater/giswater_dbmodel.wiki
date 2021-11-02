***
## Description
Get attribute table dialog, filters and values from database relation

## Input example
```TSQL
SELECT gw_fct_setdimensioning($${
"client":{"device":9, "infoType":100, "lang":"ES"},
"form":{}, "feature":{"tableName":"dimensions", "id":2},
"data":{"fields":{"distance":"15","depth":"1"}}}$$)
```

## Output example
```json
{
  "status": "Accepted",
  "message": "Dimensioning update succesfully",
  "version": {
    "value": "3.5.002"
  },
  "body": {
    "feature": {}
  }
}
```