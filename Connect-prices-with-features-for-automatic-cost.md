There few things to know.

## Mains
Giswater connects prices with feature elements through catalogs. Only the information related to dimensions (depth or length) is captured from feature. The rest of data comes from catalogs 

## Steps

### 1. Import prices into database.
You can use the import csv tool and the sample csv files `\plugins\giswater\resources\example\csv\db_prices_*` to import your first prices database
Tables plan_price and plan_price_cat will be filled 

### 2. Set currency 
On config_param_system set parameter `admin_currency`

### 3. Connect prices with catalogs and set dimension values.</p>
#### CAT_ARC</p>

PRICES: [cost], [cost_unit], [m2bottom_cost], [m3protect_cost]</p>

DIMENSION VALUES: [dext(mm-ws)(m-ud)], [z1(m)], [z2(m)], [width(m)], [area(m2)], [estimated_depth(m)], [bulk(mm)] </p>

For more detail: [cat_arc](https://github.com/Giswater/giswater_dbmodel/wiki/cat_arc>)</p>

#### CAT_NODE</p>

PRICES: [cost], [cost_unit]</p>

DIMENSION VALUES [estimated_depth(m)]</p>

For more detail: [cat_node](https://github.com/Giswater/giswater_dbmodel/wiki/cat_node>)</p>

#### CAT_PAVEMENT</p>

PRICES: [m2_cost]</p>

DIMENSION VALUES: [thickness(m)]</p>

For more detail: [cat_pavement](https://github.com/Giswater/giswater_dbmodel/wiki/cat_pavement>)</p>

#### CAT_SOIL</p>

PRICES: [m3exc_cost], [m3fill_cost], [m3excess_cost], [m2trenchl_cost]</p>

DIMENSION VALUES: [y_param(m/m)], [b(m)], [trenchlinning(%)]</p>

For more detail: [cat_soil](https://github.com/Giswater/giswater_dbmodel/wiki/cat_soil>)</p>

### 4. Check data</p>

Check arcs have values on pavcat_id, soilcat_id and arccat_id</p>

Check nodes have values on nodecat_id</p>

Check connecs have links relateds and values on arc_id column</p>


### Hint: You can take a look on example projects how to do it, or see image below</p>

<p align="left">
  <img width="1800" src="https://github.com/Giswater/docs/blob/master/github/img/cross-section.png">
</p>

### 5. Enjoy it!!!</p>