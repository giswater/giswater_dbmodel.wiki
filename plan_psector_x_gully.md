---
## Description:
Table of relations between gullies and planification sectors.
## Fields:


| Column name | Data type | Description | Example | 
|:---:|:---:|:---:|:---:
 id | serial |Id||
  gully_id | character varying(16) |Id of gully included into psector||
   arc_id | character varying(16)|Id of arc to which new gully is connected||
psector_id | integer  |Id of psector, defined on [plan_psector](https://github.com/Giswater/giswater_dbmodel/wiki/plan_psector)||
  state | smallint  |State of feature inside psector||
  doable | boolean  |If true, feature value enters into calculation of psector budget||
  descript | character varying(254) |Description||
  link_geom |geometry(LineString,SRID) |Line geometry of link, which connects gully with network|||
  vnode_geom | geometry(Point,SRID) |Point geometry of vnode, final point of link||
  userdefined_geom | boolean |If true, link geometry is drawn by user||