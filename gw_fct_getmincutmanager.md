***
## Description
Get dialog and list of all mincuts on network
## Input example
```TSQL
SELECT gw_fct_getmincutmanager($${
"client":{"device":4, "infoType":1, "lang":"ES", "user_name":"test"}, "form":{}, 
"feature":{}, 
"data":{"mincut_data":{}, "device":3, "lang":"es"}}$$);	
```
**Common input parameters:**[ (`client`, `form`, `feature`)](https://github.com/Giswater/giswater_dbmodel/wiki/PLpgSQL-function-input-parameters)

**Specific input parameters:** (`data`)<br/> 
We always work with names as much autodocumented as possible. If you feel some else please request it to info@giswater.org.

**Common output parameters:**[ (`status`, `message`, `version`)](https://github.com/Giswater/giswater_dbmodel/wiki/PLpgSQL-function-output-parameters)

**Specific output parameters:** (`body`)<br/> 
We always work with names as much autodocumented as possible. If you feel some else please request it to info@giswater.org.

## Output example
```yaml
{
  "status": "Accepted",
  "apiVersion": {
    "value": "3.4.034"
  },
  "formInfo": {
    "formId": "F45",
    "formName": "MINCUT_MANAGEMENT"
  },
  "formTabs": [
    {
      "tabName": "planified",
      "tabLabel": "Planificats",
      "tabText": "",
      "active": true,
      "fields": [
        {
          "label": "Municipi:",
          "name": "mincut_muni",
          "type": "combo",
          "dataType": "string",
          "placeholder": "",
          "disabled": false,
          "comboNames": [
            "Sant Boi del Llobregat",
            "Sant Esteve de les Roures"
          ],
          "comboIds": [
            "1",
            "2"
          ],
          "selectedId": "1"
        },
        {
          "label": "Classe:",
          "name": "mincut_class",
          "type": "combo",
          "dataType": "string",
          "placeholder": "",
          "disabled": false,
          "comboNames": [
            "Connec mincut",
            "Hydrometer mincut",
            "Network mincut"
          ],
          "comboIds": [
            "2",
            "3",
            "1"
          ],
          "selectedId": "1"
        },
        {
          "label": "Expedient:",
          "name": "mincut_workorder",
          "type": "typeahead",
          "dataType": "string",
          "placeholder": "",
          "disabled": false,
          "noresultsMsg": "No results",
          "loadingMsg": "Searching..."
        },
        {
          "label": null,
          "name": "divider",
          "type": "formDivider",
          "dataType": "string",
          "placeholder": null,
          "disabled": true,
          "value": ""
        },
        {
          "label": "Llistat talls planificats",
          "active": 1,
          "name": "talls",
          "type": "list",
          "dataType": "string",
          "disabled": true,
          "value": [
            {
              "sys_id": 85,
              "sys_search": "85-Avenida del General Prim-abofill",
              "Data planificada": null,
              "Mincut Id": 85,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Avenida del General Prim",
              "sys_x": 419531.322003921,
              "sys_y": 4576491.64426131,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 84,
              "sys_search": "84-Avenida del General Prim-abofill",
              "Data planificada": null,
              "Mincut Id": 84,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Avenida del General Prim",
              "sys_x": 419531.322003921,
              "sys_y": 4576491.64426131,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 79,
              "sys_search": "79-Avenida del General Prim-abofill",
              "Data planificada": null,
              "Mincut Id": 79,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Avenida del General Prim",
              "sys_x": 419543.588623314,
              "sys_y": 4576486.99035924,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 77,
              "sys_search": "77-Calle de Francesc Layret-abofill",
              "Data planificada": null,
              "Mincut Id": 77,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Calle de Francesc Layret",
              "sys_x": 418979.734634689,
              "sys_y": 4576676.91290987,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 76,
              "sys_search": "76-Ronda de Sant Ramon-abofill",
              "Data planificada": null,
              "Mincut Id": 76,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Ronda de Sant Ramon",
              "sys_x": 419263.714785635,
              "sys_y": 4576704.67482214,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 74,
              "sys_search": "74-Avenida del General Prim-abofill",
              "Data planificada": null,
              "Mincut Id": 74,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Avenida del General Prim",
              "sys_x": 419174.173200899,
              "sys_y": 4576636.99152716,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 73,
              "sys_search": "73-Calle de la Mare de Deu de Montserrat-abofill",
              "Data planificada": null,
              "Mincut Id": 73,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Calle de la Mare de Deu de Montserrat",
              "sys_x": 419363.003288897,
              "sys_y": 4576516.98860209,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 71,
              "sys_search": "71-Calle de Salvador Seguí-test",
              "Data planificada": null,
              "Mincut Id": 71,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Calle de Salvador Seguí",
              "sys_x": 419267.288698129,
              "sys_y": 4576615.56717337,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 70,
              "sys_search": "70-Calle de Francesc Layret-test",
              "Data planificada": null,
              "Mincut Id": 70,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Calle de Francesc Layret",
              "sys_x": 419024.46839387,
              "sys_y": 4576717.76049221,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 69,
              "sys_search": "69-Calle de Federico Garcia Lorca-abofill",
              "Data planificada": null,
              "Mincut Id": 69,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Calle de Federico Garcia Lorca",
              "sys_x": 419089.05523601,
              "sys_y": 4576388.48684806,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 68,
              "sys_search": "68-Ronda de Sant Ramon-abofill",
              "Data planificada": "2022-05-12",
              "Mincut Id": 68,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Ronda de Sant Ramon",
              "sys_x": 419128.084258009,
              "sys_y": 4576796.87987689,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 65,
              "sys_search": "65-Avenida del General Prim-test",
              "Data planificada": null,
              "Mincut Id": 65,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Avenida del General Prim",
              "sys_x": 419291.211817474,
              "sys_y": 4576684.74904953,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 64,
              "sys_search": "64-Ronda de Sant Ramon-abofill",
              "Data planificada": null,
              "Mincut Id": 64,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Ronda de Sant Ramon",
              "sys_x": 419209.067217926,
              "sys_y": 4576742.18738942,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 61,
              "sys_search": "61-Ronda de Sant Ramon-abofill",
              "Data planificada": null,
              "Mincut Id": 61,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Ronda de Sant Ramon",
              "sys_x": 419145.828972772,
              "sys_y": 4576784.89817687,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 60,
              "sys_search": "60-Ronda de Sant Ramon-abofill",
              "Data planificada": null,
              "Mincut Id": 60,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Ronda de Sant Ramon",
              "sys_x": 419135.544372747,
              "sys_y": 4576791.84261041,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 59,
              "sys_search": "59-Ronda de Sant Ramon-abofill",
              "Data planificada": null,
              "Mincut Id": 59,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Ronda de Sant Ramon",
              "sys_x": 418692.455336224,
              "sys_y": 4577654.59962231,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 58,
              "sys_search": "58-Avenida de la Torre de la Vila-abofill",
              "Data planificada": null,
              "Mincut Id": 58,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Avenida de la Torre de la Vila",
              "sys_x": 419445.947078714,
              "sys_y": 4576447.57406612,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 57,
              "sys_search": "57-Calle de Federico Garcia Lorca-abofill",
              "Data planificada": null,
              "Mincut Id": 57,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Calle de Federico Garcia Lorca",
              "sys_x": 419107.457435906,
              "sys_y": 4576304.03882692,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 56,
              "sys_search": "56-Avenida del General Prim-abofill",
              "Data planificada": null,
              "Mincut Id": 56,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Avenida del General Prim",
              "sys_x": 419143.600659124,
              "sys_y": 4576626.01255175,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 55,
              "sys_search": "55-Ronda de Sant Ramon-abofill",
              "Data planificada": null,
              "Mincut Id": 55,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Ronda de Sant Ramon",
              "sys_x": 419081.817108894,
              "sys_y": 4576827.52962211,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 53,
              "sys_search": "53-Ronda de Sant Ramon-abofill",
              "Data planificada": null,
              "Mincut Id": 53,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Ronda de Sant Ramon",
              "sys_x": 419139.886850081,
              "sys_y": 4576788.91045503,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 50,
              "sys_search": "50-Calle d'Antoni Gaudí-geoadmin",
              "Data planificada": null,
              "Mincut Id": 50,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Calle d'Antoni Gaudí",
              "sys_x": 418626.992482582,
              "sys_y": 4577892.2049161,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 46,
              "sys_search": "46-Avenida del General Prim-geoadmin",
              "Data planificada": null,
              "Mincut Id": 46,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Avenida del General Prim",
              "sys_x": 419120.886000568,
              "sys_y": 4576630.71667565,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 45,
              "sys_search": "45-Calle de Salvador Seguí-geoadmin",
              "Data planificada": null,
              "Mincut Id": 45,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Calle de Salvador Seguí",
              "sys_x": 419221.982769595,
              "sys_y": 4576690.99237502,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 44,
              "sys_search": "44-test-Calle de Galicia",
              "Data planificada": null,
              "Mincut Id": 44,
              "Expedient": "test",
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Calle de Galicia",
              "sys_x": 418983.423961289,
              "sys_y": 4576875.14564242,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 43,
              "sys_search": "43-21-Calle de Jordi Rubió i Balaguer",
              "Data planificada": null,
              "Mincut Id": 43,
              "Expedient": "21",
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Calle de Jordi Rubió i Balaguer",
              "sys_x": 418962.85396896,
              "sys_y": 4576842.75863926,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 41,
              "sys_search": "41-Calle de Francesc Layret-geoadmin",
              "Data planificada": null,
              "Mincut Id": 41,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Calle de Francesc Layret",
              "sys_x": 419003.821482004,
              "sys_y": 4576672.00380493,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 40,
              "sys_search": "40-test-",
              "Data planificada": null,
              "Mincut Id": 40,
              "Expedient": "test",
              "Municipi": "Sant Boi del Llobregat",
              "Via": null,
              "sys_x": 419063.439811633,
              "sys_y": 4576642.89061306,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 39,
              "sys_search": "39-test-",
              "Data planificada": null,
              "Mincut Id": 39,
              "Expedient": "test",
              "Municipi": "Sant Boi del Llobregat",
              "Via": null,
              "sys_x": 419100.061767799,
              "sys_y": 4576652.45077462,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 38,
              "sys_search": "38-Calle Legalitat-geoadmin",
              "Data planificada": null,
              "Mincut Id": 38,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Calle Legalitat",
              "sys_x": 418945.289761248,
              "sys_y": 4576666.97470492,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 37,
              "sys_search": "37-Ronda de Sant Ramon-geoadmin",
              "Data planificada": null,
              "Mincut Id": 37,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Ronda de Sant Ramon",
              "sys_x": 419067.312181373,
              "sys_y": 4576826.03457616,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 35,
              "sys_search": "35-Avenida de la Torre de la Vila-geoadmin",
              "Data planificada": null,
              "Mincut Id": 35,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Avenida de la Torre de la Vila",
              "sys_x": 419508.173143385,
              "sys_y": 4576487.60449855,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 34,
              "sys_search": "34-Avenida del General Prim-geoadmin",
              "Data planificada": null,
              "Mincut Id": 34,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Avenida del General Prim",
              "sys_x": 419146.310845766,
              "sys_y": 4576625.46226283,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 33,
              "sys_search": "33-Calle de Salvador Espriu-geoadmin",
              "Data planificada": null,
              "Mincut Id": 33,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Calle de Salvador Espriu",
              "sys_x": 418974.68188326,
              "sys_y": 4576860.65572034,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 32,
              "sys_search": "32-Avenida del General Prim-geoadmin",
              "Data planificada": null,
              "Mincut Id": 32,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Avenida del General Prim",
              "sys_x": 419370.177989569,
              "sys_y": 4576614.69315884,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 31,
              "sys_search": "31-Calle de Francesc Layret-geoadmin",
              "Data planificada": null,
              "Mincut Id": 31,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Calle de Francesc Layret",
              "sys_x": 418979.438304113,
              "sys_y": 4576676.97330457,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 30,
              "sys_search": "30-Calle Legalitat-geoadmin",
              "Data planificada": null,
              "Mincut Id": 30,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Calle Legalitat",
              "sys_x": 419024.81035664,
              "sys_y": 4576526.48576695,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 29,
              "sys_search": "29-Avenida de Aragó-geoadmin",
              "Data planificada": null,
              "Mincut Id": 29,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Avenida de Aragó",
              "sys_x": 418858.250724259,
              "sys_y": 4576746.99892052,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 28,
              "sys_search": "28-Avenida de Aragó-geoadmin",
              "Data planificada": null,
              "Mincut Id": 28,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Avenida de Aragó",
              "sys_x": 418854.43964206,
              "sys_y": 4576586.54397995,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 27,
              "sys_search": "27-Ronda de Sant Ramon-geoadmin",
              "Data planificada": null,
              "Mincut Id": 27,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Ronda de Sant Ramon",
              "sys_x": 419058.928918308,
              "sys_y": 4576813.60897196,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 24,
              "sys_search": "24--geoadmin",
              "Data planificada": null,
              "Mincut Id": 24,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": null,
              "sys_x": 419071.287188493,
              "sys_y": 4576641.22760501,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 23,
              "sys_search": "23-test-Calle de Francesc Layret",
              "Data planificada": "2021-03-08",
              "Mincut Id": 23,
              "Expedient": "test",
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Calle de Francesc Layret",
              "sys_x": 418995.448129629,
              "sys_y": 4576673.71036557,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 21,
              "sys_search": "21-Ronda de Sant Ramon-geoadmin",
              "Data planificada": null,
              "Mincut Id": 21,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Ronda de Sant Ramon",
              "sys_x": 419067.494339174,
              "sys_y": 4576837.09071088,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 20,
              "sys_search": "20-Calle de Francesc Layret-geoadmin",
              "Data planificada": null,
              "Mincut Id": 20,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Calle de Francesc Layret",
              "sys_x": 419070.222095284,
              "sys_y": 4576835.20745087,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 19,
              "sys_search": "19-Calle de Francesc Layret-geoadmin",
              "Data planificada": null,
              "Mincut Id": 19,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Calle de Francesc Layret",
              "sys_x": 419066.888415566,
              "sys_y": 4576837.50904436,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 18,
              "sys_search": "18-Calle de Francesc Layret-geoadmin",
              "Data planificada": null,
              "Mincut Id": 18,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Calle de Francesc Layret",
              "sys_x": 419069.415255757,
              "sys_y": 4576835.76449796,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 17,
              "sys_search": "17-Calle de Josep Trueta-geoadmin",
              "Data planificada": null,
              "Mincut Id": 17,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Calle de Josep Trueta",
              "sys_x": 418943.259116941,
              "sys_y": 4576456.92850679,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 16,
              "sys_search": "16-Calle de Josep Trueta-geoadmin",
              "Data planificada": null,
              "Mincut Id": 16,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Calle de Josep Trueta",
              "sys_x": 419410.513756553,
              "sys_y": 4576569.42170343,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 15,
              "sys_search": "15-Calle de Francesc Layret-geoadmin",
              "Data planificada": null,
              "Mincut Id": 15,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Calle de Francesc Layret",
              "sys_x": 419066.753434085,
              "sys_y": 4576837.60223643,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 14,
              "sys_search": "14-Calle de Josep Trueta-geoadmin",
              "Data planificada": null,
              "Mincut Id": 14,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Calle de Josep Trueta",
              "sys_x": 419291.540913649,
              "sys_y": 4576618.20647456,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 12,
              "sys_search": "12-Calle de Josep Trueta-geoadmin",
              "Data planificada": null,
              "Mincut Id": 12,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Calle de Josep Trueta",
              "sys_x": 419118.209359569,
              "sys_y": 4576648.65113482,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 11,
              "sys_search": "11-Calle d'Antoni Rubió i LLuch-geoadmin",
              "Data planificada": "2021-02-18",
              "Mincut Id": 11,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Calle d'Antoni Rubió i LLuch",
              "sys_x": 418394.145055196,
              "sys_y": 4577722.25212546,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 10,
              "sys_search": "10-Calle de Lepant-geoadmin",
              "Data planificada": null,
              "Mincut Id": 10,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Calle de Lepant",
              "sys_x": 418588.017106979,
              "sys_y": 4577956.60481842,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 9,
              "sys_search": "9-Calle de Lepant-geoadmin",
              "Data planificada": null,
              "Mincut Id": 9,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Calle de Lepant",
              "sys_x": 418588.017106979,
              "sys_y": 4577956.60481842,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 8,
              "sys_search": "8-Calle de Lepant-geoadmin",
              "Data planificada": null,
              "Mincut Id": 8,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Calle de Lepant",
              "sys_x": 418588.017106979,
              "sys_y": 4577956.60481842,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 7,
              "sys_search": "7-Avenida Can Carreras-geoadmin",
              "Data planificada": null,
              "Mincut Id": 7,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Avenida Can Carreras",
              "sys_x": 418450.306870789,
              "sys_y": 4577994.73569339,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 6,
              "sys_search": "6-Ronda de Sant Ramon-geoadmin",
              "Data planificada": null,
              "Mincut Id": 6,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Ronda de Sant Ramon",
              "sys_x": 418598.785546287,
              "sys_y": 4577958.28613609,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 5,
              "sys_search": "5-Calle d'Antoni Gaudí-geoadmin",
              "Data planificada": null,
              "Mincut Id": 5,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Calle d'Antoni Gaudí",
              "sys_x": 418398.961244683,
              "sys_y": 4577870.40470054,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 4,
              "sys_search": "4-Calle de Roselló-geoadmin",
              "Data planificada": null,
              "Mincut Id": 4,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Calle de Roselló",
              "sys_x": 418621.243331809,
              "sys_y": 4577787.20048921,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 3,
              "sys_search": "3-Calle de Roselló-geoadmin",
              "Data planificada": null,
              "Mincut Id": 3,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Calle de Roselló",
              "sys_x": 418621.243331809,
              "sys_y": 4577787.20048921,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 2,
              "sys_search": "2-Avenida de la Torre de la Vila-geoadmin",
              "Data planificada": "2021-02-22",
              "Mincut Id": 2,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Avenida de la Torre de la Vila",
              "sys_x": 419495.719395429,
              "sys_y": 4576463.39873561,
              "sys_id_name": "arc"
            }
          ]
        }
      ]
    },
    {
      "tabName": "on_going",
      "tabLabel": "En curs",
      "tabText": "",
      "active": false,
      "fields": [
        {
          "label": "Municipi:",
          "name": "mincut_muni",
          "type": "combo",
          "dataType": "string",
          "placeholder": "",
          "disabled": false,
          "comboNames": [
            "Sant Boi del Llobregat",
            "Sant Esteve de les Roures"
          ],
          "comboIds": [
            "1",
            "2"
          ],
          "selectedId": "1"
        },
        {
          "label": "Classe:",
          "name": "mincut_class",
          "type": "combo",
          "dataType": "string",
          "placeholder": "",
          "disabled": false,
          "comboNames": [
            "Connec mincut",
            "Hydrometer mincut",
            "Network mincut"
          ],
          "comboIds": [
            "2",
            "3",
            "1"
          ],
          "selectedId": "1"
        },
        {
          "label": "Expedient:",
          "name": "mincut_workorder",
          "type": "typeahead",
          "dataType": "string",
          "placeholder": "",
          "disabled": false,
          "noresultsMsg": "No results",
          "loadingMsg": "Searching..."
        },
        {
          "label": null,
          "name": "divider",
          "type": "formDivider",
          "dataType": "string",
          "placeholder": null,
          "disabled": true,
          "value": ""
        },
        {
          "label": "Llistat talls en execució",
          "name": "talls",
          "type": "list",
          "dataType": "string",
          "disabled": true,
          "value": {}
        }
      ]
    },
    {
      "tabName": "executed",
      "tabLabel": "Executats",
      "tabText": "",
      "active": false,
      "fields": [
        {
          "label": "Municipi:",
          "name": "mincut_muni",
          "type": "combo",
          "dataType": "string",
          "placeholder": "",
          "disabled": false,
          "comboNames": [
            "Sant Boi del Llobregat",
            "Sant Esteve de les Roures"
          ],
          "comboIds": [
            "1",
            "2"
          ],
          "selectedId": "1"
        },
        {
          "label": "Classe:",
          "name": "mincut_class",
          "type": "combo",
          "dataType": "string",
          "placeholder": "",
          "disabled": false,
          "comboNames": [
            "Connec mincut",
            "Hydrometer mincut",
            "Network mincut"
          ],
          "comboIds": [
            "2",
            "3",
            "1"
          ],
          "selectedId": "1"
        },
        {
          "label": "Expedient:",
          "name": "mincut_workorder",
          "type": "typeahead",
          "dataType": "string",
          "placeholder": "",
          "disabled": false,
          "noresultsMsg": "No results",
          "loadingMsg": "Searching..."
        },
        {
          "label": null,
          "name": "divider",
          "type": "formDivider",
          "dataType": "string",
          "placeholder": null,
          "disabled": true,
          "value": ""
        },
        {
          "label": "Llistat talls finalitzats",
          "name": "talls",
          "type": "list",
          "dataType": "string",
          "disabled": true,
          "value": [
            {
              "sys_id": 83,
              "sys_search": "83-Avenida del General Prim-abofill",
              "Data execució": "2022-05-25",
              "Mincut Id": 83,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Avenida del General Prim",
              "sys_x": 419531.322003921,
              "sys_y": 4576491.64426131,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 82,
              "sys_search": "82-Calle de Francesc Layret-abofill",
              "Data execució": "2022-05-17",
              "Mincut Id": 82,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Calle de Francesc Layret",
              "sys_x": 418982.136289541,
              "sys_y": 4576676.42343213,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 78,
              "sys_search": "78-Avenida del General Prim-abofill",
              "Data execució": "2022-05-13",
              "Mincut Id": 78,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Avenida del General Prim",
              "sys_x": 419534.178996386,
              "sys_y": 4576491.64387827,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 75,
              "sys_search": "75-Avenida del General Prim-abofill",
              "Data execució": "2022-05-13",
              "Mincut Id": 75,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Avenida del General Prim",
              "sys_x": 419207.534118187,
              "sys_y": 4576633.3897871,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 67,
              "sys_search": "67-Avenida de Aragó-abofill",
              "Data execució": "2022-05-11",
              "Mincut Id": 67,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Avenida de Aragó",
              "sys_x": 418871.12069829,
              "sys_y": 4576487.19403094,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 54,
              "sys_search": "54-TEST-Avenida del General Prim",
              "Data execució": "2021-06-16",
              "Mincut Id": 54,
              "Expedient": "TEST",
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Avenida del General Prim",
              "sys_x": 419218.888237411,
              "sys_y": 4576670.03894206,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 52,
              "sys_search": "52-Ronda de Sant Ramon-geoadmin",
              "Data execució": "2021-04-20",
              "Mincut Id": 52,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Ronda de Sant Ramon",
              "sys_x": 419116.449941869,
              "sys_y": 4576631.65676066,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 51,
              "sys_search": "51-5434-Ronda de Sant Ramon",
              "Data execució": "2021-04-20",
              "Mincut Id": 51,
              "Expedient": "5434",
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Ronda de Sant Ramon",
              "sys_x": 419118.321063435,
              "sys_y": 4576803.4722437,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 49,
              "sys_search": "49-11111-Avenida del General Prim",
              "Data execució": "2021-04-14",
              "Mincut Id": 49,
              "Expedient": "11111",
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Avenida del General Prim",
              "sys_x": 419217.766007115,
              "sys_y": 4576662.44019179,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 48,
              "sys_search": "48-121212-Avenida del General Prim",
              "Data execució": "2021-04-14",
              "Mincut Id": 48,
              "Expedient": "121212",
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Avenida del General Prim",
              "sys_x": 419112.298589562,
              "sys_y": 4576649.88869831,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 47,
              "sys_search": "47-Avenida del General Prim-geoadmin",
              "Data execució": "2021-04-14",
              "Mincut Id": 47,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Avenida del General Prim",
              "sys_x": 419156.422745735,
              "sys_y": 4576623.40909554,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 42,
              "sys_search": "42-test-Ronda de Sant Ramon",
              "Data execució": "2021-04-09",
              "Mincut Id": 42,
              "Expedient": "test",
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Ronda de Sant Ramon",
              "sys_x": 419017.890940262,
              "sys_y": 4576683.62083628,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 36,
              "sys_search": "36--geoadmin",
              "Data execució": "2021-03-22",
              "Mincut Id": 36,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": null,
              "sys_x": 418861.473509291,
              "sys_y": 4576929.41077754,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 26,
              "sys_search": "26--geoadmin",
              "Data execució": "2021-03-09",
              "Mincut Id": 26,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": null,
              "sys_x": 419056.793706865,
              "sys_y": 4576511.99514823,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 25,
              "sys_search": "25-111111212-",
              "Data execució": "2021-03-09",
              "Mincut Id": 25,
              "Expedient": "111111212",
              "Municipi": "Sant Boi del Llobregat",
              "Via": null,
              "sys_x": 418955.878229019,
              "sys_y": 4576559.80318834,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 22,
              "sys_search": "22--geoadmin",
              "Data execució": "2021-03-08",
              "Mincut Id": 22,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": null,
              "sys_x": 419065.955457295,
              "sys_y": 4576838.15316463,
              "sys_id_name": "arc"
            }
          ]
        }
      ]
    },
    {
      "tabName": "virtual",
      "tabLabel": "Virtuals",
      "tabText": "",
      "active": false,
      "fields": [
        {
          "label": "Municipi:",
          "name": "mincut_muni",
          "type": "combo",
          "dataType": "string",
          "placeholder": "",
          "disabled": false,
          "comboNames": [
            "Sant Boi del Llobregat",
            "Sant Esteve de les Roures"
          ],
          "comboIds": [
            "1",
            "2"
          ],
          "selectedId": "1"
        },
        {
          "label": "Classe:",
          "name": "mincut_class",
          "type": "combo",
          "dataType": "string",
          "placeholder": "",
          "disabled": false,
          "comboNames": [
            "Connec mincut",
            "Hydrometer mincut",
            "Network mincut"
          ],
          "comboIds": [
            "2",
            "3",
            "1"
          ],
          "selectedId": "1"
        },
        {
          "label": "Expedient:",
          "name": "mincut_workorder",
          "type": "typeahead",
          "dataType": "string",
          "placeholder": "",
          "disabled": false,
          "noresultsMsg": "No results",
          "loadingMsg": "Searching..."
        },
        {
          "label": null,
          "name": "divider",
          "type": "formDivider",
          "dataType": "string",
          "placeholder": null,
          "disabled": true,
          "value": ""
        },
        {
          "label": "Llistat talls planificats",
          "active": 1,
          "name": "talls",
          "type": "list",
          "dataType": "string",
          "disabled": true,
          "value": [
            {
              "sys_id": 81,
              "sys_search": "81-Avenida del General Prim-abofill",
              "Data planificada": "2022-05-18",
              "Mincut Id": 81,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Avenida del General Prim",
              "sys_x": 419079.714950375,
              "sys_y": 4576656.71087582,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 80,
              "sys_search": "80-Avenida del General Prim-abofill",
              "Data planificada": "2022-05-18",
              "Mincut Id": 80,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Avenida del General Prim",
              "sys_x": 419102.104581103,
              "sys_y": 4576652.02306196,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 72,
              "sys_search": "72-Calle de Salvador Espriu-abofill",
              "Data planificada": "2022-05-14",
              "Mincut Id": 72,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Calle de Salvador Espriu",
              "sys_x": 418986.853949831,
              "sys_y": 4576784.97047401,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 66,
              "sys_search": "66-test_claudia-Avenida del General Prim",
              "Data planificada": null,
              "Mincut Id": 66,
              "Expedient": "test_claudia",
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Avenida del General Prim",
              "sys_x": 419157.987432703,
              "sys_y": 4576640.32262754,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 63,
              "sys_search": "63-Avenida del General Prim-abofill",
              "Data planificada": null,
              "Mincut Id": 63,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Avenida del General Prim",
              "sys_x": 419224.140714416,
              "sys_y": 4576705.60406734,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 62,
              "sys_search": "62-Avenida del General Prim-test",
              "Data planificada": null,
              "Mincut Id": 62,
              "Expedient": null,
              "Municipi": "Sant Boi del Llobregat",
              "Via": "Avenida del General Prim",
              "sys_x": 419245.972106697,
              "sys_y": 4576695.28877509,
              "sys_id_name": "arc"
            },
            {
              "sys_id": 1,
              "sys_search": "1-32-",
              "Data planificada": "2021-02-21",
              "Mincut Id": 1,
              "Expedient": "32",
              "Municipi": "Sant Boi del Llobregat",
              "Via": null,
              "sys_x": 419220.431220196,
              "sys_y": 4576680.48665578,
              "sys_id_name": "arc"
            }
          ]
        }
      ]
    }
  ]
}
```