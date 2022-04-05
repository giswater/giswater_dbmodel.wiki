In order to connect Giswater with CRM and SCADA values there are some tips you need to know:

Giswater arquitecture is enabled to work with CRM and SCADA values. On database there some tables and views to work with:

Link GIS with CRM enables to:

[- To show customer information using GIS dialogs](https://github.com/Giswater/giswater_dbmodel/wiki/crminfo-gis-dialogs)<br/>
[- To generate water balances to identify losses](https://github.com/Giswater/giswater_dbmodel/wiki/water-balances)<br/>
[- To create EPANET files using real data from specific period](https://github.com/Giswater/giswater_dbmodel/wiki/epanet-crm-period)<br/>

**SHOW CUSTOMER INFORMATION USING GIS DIALOGS**
To show customer informaton using GIS dialogs there two approach

1) Customers data is not stored on GIS. Only a link between GIS-CRM and some id is stored on GIS for each customer.  To work with the CRM software needs to publish an specific URL for each customer. GIS only have informatión of the URL. By clicking on link the html page for specific user is shown.

2) Customer data is stored on GIS. In this case some data from CRM software could be stored on `ext_rtc_hydrometer` table. Some transfer process need to be triggered to update this table every day from CRM to GIS. 

After that, on hydrometer tab for connec dialog you can show this info (including the button to link to the CRM software).


**GENERATE WATER BALANCES TO IDENTIFY LOSSES**
Giswater is capable of generate water balances joining information from CRM values and SCADA values. The main issues to known are:

The mapzones analysis algorithm is enable to relate hydrometers & connecs with dma. To do this you need to configure and trigger it:


![image](https://github.com/Giswater/docs/blob/master/github/img/wbalance_link_dma_connec.png)

## Creating Schema and project using Giswater plugin on Qgis:
Hereafter you can find how to create an easy fast-start, considering you have all the programs, and an **adequate DB connection** (all required extensions for the plugin to work were added on the particular DB):

Values from SCADA can be stored on
ext_rtc_hydrometer_state

2- DATABASE TABLES

Values from CRM can be stored pn
ext_rtc_hydrometer
ext_rtc_hydrometer_x_data


3- QGIS FEATURES