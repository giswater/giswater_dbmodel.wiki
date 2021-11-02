**admin_crm_periodseconds_vdefault** – Default value used if ext_cat_period doesn't have date values or they are incorrect<br>
`Default:` 2592000

**admin_crm_schema** - Folder to store daily executed scripts<br>
`Default:` FALSE

**admin_crm_script_folderpath** - Variable to check if crm schema exists<br>
`Default:` c:\\gis\\dailyscript

**admin_currency** - Type of currency used to calculate budgets<br>
`Default:` {"id":"EUR", "descript":"EURO", "symbol":"€"}

**admin_customform_param** - Custom form tab labels<br>
`Default:` {"custom_form_tab_labels":[{"index":"0", "text":"Main data"}, {"index":"1", "text":"Additional data"}]}

**admin_daily_updates** - Variable to check if daily updates are used<br>
`Default:` FALSE

**admin_daily_updates_mails** - Daily update mails<br>
`Default:` {"mails": [{"mail":"info@&#65279;bgeo.es"},{"mail":"info@&#65279;giswater.org"}]}

**admin_exploitation_x_user** - Parameters to identify if system has enabled restriction for users in function of exploitation<br>
`Default:` FALSE

**admin_i18n_update_mode** - Manage updates of i18n labels and tooltips. <br>
0: update always owerwriting current values, 1: update only when value is null, 2:never update<br>
`Default:` 1

**admin_python_folderpath** - Python folder path<br>
`Default:` c:/program files/qgis 3.4/apps/Python37

**admin_raster_dem** - Use raster DEM for elevation values<br>
`Default:` FALSE

**admin_schema_info** - Basic information about schema<br>
`Default:` {"name":"","descript":"","author":"postgres","date":"28-10-2020"}

**admin_utils_schema** - System parameter which identifies existing schema in the database with common information. Used in those organizations which share cartography with more than on production schema(ws/ud). In this case, information is propagated to both schemas using views<br>
`Default:` NULL

**admin_version** - Search configuration parameters<br>
`Default:` 3.5.002

**admin_vpn_permissions** - Variable to check if vpn connexion with server is used in order to assign correct permissions to the database<br>
`Default:` FALSE