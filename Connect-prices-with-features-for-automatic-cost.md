There few things to know.

## Mains
Giswater connects prices with feature elements trhough catalogs. Only the information related to dimensions (depth or length) is captured from feature. The rest of data comes from catalogs 

First of all, prices data (blue ones on image below) comes from plan_prices tables. After fill prices on cat_soil, cat_arc and cat_pavement you only need to fill geometry data (black ones) to work with cross-section:</p>
<p align="left">
  <img width="1800" src="https://github.com/Giswater/docs/blob/master/github/img/cross-section.png">
</p>


## Steps

1. Start with prices on database.
You can use the import csv tool and the sample csv files `\plugins\giswater\resources\example\csv\db_prices_*` to import your first prices database
Tables plan_price and plan_price_cat will be filled 

2. Connect prices with catalogs
Use 




3. Enjoy it