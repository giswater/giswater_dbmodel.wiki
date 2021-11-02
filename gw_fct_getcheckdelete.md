***
## Description
Function to check if one feature is deletable or not

## Input example
```TSQL
SELECT gw_fct_getcheckdelete($${
"client":{"device":4, "infoType":1, "lang":"ES"},
"form":{}, "feature":{"id":"1007","featureType":"NODE"},
"data":{}}$$)
```

## Output example
```yaml
{
  "status": "Accepted",
  "message": {
    "level": 1,
    "text": "Analysis done successfully"
  },
  "version": "3.5.002",
  "body": {
    "form": {},
    "data": {
      "info": {
        "geometryType": "",
        "values": {}
      }
    }
  }
}
```