There few things to know.

## Mains
Giswater connects prices with feature elements through catalogs. Only the information related to dimensions (depth or length) is captured from feature. The rest of data comes from catalogs 

First of all, prices data (blue ones on image below) comes from plan_prices tables. After fill prices on cat_soil, cat_arc and cat_pavement you only need to fill geometry data (black ones) to work with cross-section:</p>
<p align="left">
  <img width="1800" src="https://github.com/Giswater/docs/blob/master/github/img/cross-section.png">
</p>


## Steps

### 1. Import prices into database.
You can use the import csv tool and the sample csv files `\plugins\giswater\resources\example\csv\db_prices_*` to import your first prices database
Tables plan_price and plan_price_cat will be filled 

### 2. Set currency 
On config_param_system set parameter `sys_currency`

### 3. Connect prices with catalogs.
#### cat_arc
See cat_arc<https://github.com/Giswater/giswater_dbmodel/wiki/cat_arc>

cost
cost_unit
m2bottom_cost
m3protect_cost

cat_node -> cost, cost_unit
cat_pavement -> m2_cost
cat_soil -> m3exc_cost, m3fill_cost, m3excess_cost, m2trenchl_cost

### 4. Add dimension values on catalogs
cat_arc -> dext, z1 (m) , z2 (m) , width (m), area (m2), estimated_depth (m), bulk(mm)
cat_node -> estimated_depth (m)
cat_pavement -> thickness (m)
cat_soil -> y_param, b, trenchlinning

### 5. Check data
Check arcs have values on pavcat_id, soilcat_id and arccat_id
Check nodes have values on nodecat_id
Check connecs have links relateds and values on arc_id column

Hint: You can take a look on example projects how to do it!!!

### 6. Enjoy it