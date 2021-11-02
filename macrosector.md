## Description:
Defition of agroupation of hydraulic sectors.

## Fields:
| Column name | Data type | Description | Example |
|:---:|:---:|:---:|:---:|
  macrosector_id |serial |Id|`1` | | 
  name |character varying(50)| Name of a group |`macrosector1` | | 
  descript |text |Description | | 
 undelete | boolean | If true, zone can't be deleted| `TRUE`| |  
the_geom | geometry(MultiPolygon,SRID) | Multi polygon geometry of zone | | |  
 active | boolean | If true, zone is being used on the system| `TRUE`| |   
