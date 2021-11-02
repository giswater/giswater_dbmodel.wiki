***
## Description
Function to admin constraints of given schema

## Input example
```TSQL
SELECT gw_fct_admin_manage_ct($${"client":{"lang":"ES"}, 
"data":{"action":"DROP"}}$$);

SELECT gw_fct_admin_manage_ct($${"client":{"lang":"ES"}, 
"data":{"action":"ADD"}}$$);

SELECT gw_fct_admin_manage_ct($${"client":{"lang":"ES"}, 
"data":{"action":"DISABLE TOPO-TRIGGERS"}}$$);

SELECT gw_fct_admin_manage_ct($${"client":{"lang":"ES"}, 
"data":{"action":"ENABLE TOPO-TRIGGERS"}}$$)

```

## Output example
```yaml
{
  "constraints dropped":"400","notnull dropped":"198"
}
``` 