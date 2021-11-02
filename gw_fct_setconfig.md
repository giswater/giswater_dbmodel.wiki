***
## Description
Set values on config dialog for current user

## Input example
```TSQL
SELECT gw_fct_setconfig($${
"client":{"device":4, "infoType":1, "lang":"ES"},
"form":{"formName":"config"},
"feature":{},
"data":{"fields":[{"widget":"", "value":"", "chk":"", "isChecked":"", "sysRoleId":""},
{"widget":"", "value":"", "chk":"", "isChecked":"", "sysRoleId":""}]}}$$)
```

## Output example
```yaml
{
  "status": "Accepted",
  "version": {
    "value": "3.4.019"
  },
  "body": {
    "message": {
      "level": 1,
      "text": "Process done successfully"
    },
    "form": {},
    "feature": {},
    "data": {}
  }
}
```