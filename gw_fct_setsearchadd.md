***
## Description
Set address values on search dialog for current user

## Input example
```TSQL
SELECT gw_fct_setsearchadd($${
"client":{"device":4, "infoType":1, "lang":"ES"},
"form":{"tabName":"address"}, "feature":{}, 
"data":{"filterFields":{}, "pageInfo":{}, "add_muni":{"id":"1", "name":"Sant Boi del Llobregat"}, 
"add_street":{"text":"Calle de Salvador Seguí"}, "add_postnumber":{"text":"3"}}}$$)
```

## Output example
```yaml
{
  "status": "Accepted",
  "version": {
    "value": "3.4.019"
  },
  "data": [
    {
      "display_name": "30",
      "sys_x": 419252.387206967,
      "sys_y": 4576396.9330589,
      "srid": "EPSG:25831"
    },
    {
      "display_name": "31",
      "sys_x": 419234.002632142,
      "sys_y": 4576397.40459809,
      "srid": "EPSG:25831"
    },
    {
      "display_name": "32",
      "sys_x": 419235.417019468,
      "sys_y": 4576422.38875844,
      "srid": "EPSG:25831"
    },
    {
      "display_name": "33",
      "sys_x": 419252.387403087,
      "sys_y": 4576422.86002891,
      "srid": "EPSG:25831"
    },
    {
      "display_name": "43",
      "sys_x": 419278.78670633,
      "sys_y": 4576546.36648535,
      "srid": "EPSG:25831"
    },
    {
      "display_name": "73",
      "sys_x": 419191.242159336,
      "sys_y": 4576404.84086732,
      "srid": "EPSG:25831"
    },
    {
      "display_name": "173",
      "sys_x": 419206.753309244,
      "sys_y": 4576681.00209468,
      "srid": "EPSG:25831"
    }
  ],
  "body": {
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
      },
      "zoom": {
        "margin": 50
      },
      "functionId": 2620
    }
  }
}
```