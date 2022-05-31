In this page you can find the common PLpgSQL function parameters (client, from, feature):


**"client":{**<br/>
"device":4,   `->> Device type: 1-mobile, 2-tablet, 3-web, 4-desktop`<br/>
"infoType":1,  `->> Info type: 1-full, 2-reduced`<br/>
"lang":"es_ES", `->> Language of client`<br/>
"epsg":25831}, `->> Srid of map`<br/>
"cur_user":"test_user"}, `->> Name of current user`<br/>
**}**

**"form":{**<br/>
"formName":"upsert_catalog_arc", `->> Name of the form`<br/>
"tabName":"data", `->> Name of the tab`<br/>
"editable":"TRUE", `->> Force editability of form`<br/>
"formTabs":{"active":true, "fields":{}} `->> Tabs of form`<br/>
**}**

**"feature":{**<br/>
"featureType":"arc", "feature_type: "ARC",  "type":"ARC", `->> Feature type. Need to be harmonized`<br/>
"tableName":"ve_arc_pipe", `->> Name of the table related to feature`<br/>
"idName":"arc_id", `->> Name of the column wich acts as primary key on related table`<br/>
"id":"2001", `->> Id of element`<br/>
"catFeature":"PUMP" `->> Catalog of element`<br/>
**}**

