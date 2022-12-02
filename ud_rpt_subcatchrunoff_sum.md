---
## Description:
 Data type
## Fields:

| Column name | Data type | Description | 
|:---:|:---:|:---:|
| id| int4 | Id|Id of result||
|result_id| varchar(30)|||
|subc_id| varchar(16)|Id of subcatchment, defined on [inp_subcatchment](https://github.com/Giswater/giswater_dbmodel/wiki/ud_inp_subcatchment)||
|tot_precip| numeric(12, 4)|||
|tot_runon| numeric(12, 4)|||
|tot_evap| numeric(12, 4)|||
|tot_infil| numeric(12, 4)|||
|tot_runoff| numeric(12, 4)|||
|tot_runofl| numeric(12, 4)|||
|peak_runof| numeric(12, 4)|||
|runoff_coe| numeric(12, 4)|||
|vxmax| numeric(12, 4)||| 
|vymax| numeric(12, 4)|||
|depth| numeric(12, 4)||| 
|vel| numeric(12, 4)|Calculated velocity result|| 
|vhmax| numeric(12, 6)|||