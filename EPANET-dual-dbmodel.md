# **ARC FEATURES**
On the image below you can see the difference between the inventory point of view (orange ones) and EPANET point of view (blue ones) when it comes to arc features.

<p align="center">
  <img width="900" src="https://github.com/Giswater/docs/blob/master/github/img/ws-2face-arc.png">
</p>
From the inventory point of view an ARC may be [PIPE or VARC].<Br>
From the EPANET point of view an ARC may be [PIPE, VIRTUALPUMP(*), VIRTUALVALVE(*) or UNDEFINED].<Br>
(*) VIRTUALPUMP and VIRTUALVALVE are new features created on Giswater that fit with real EPA as PUMP AND VALVE being arcs in INVENTORY WORLD.

# **NODE FEATURES**
On the image below you can see the difference between the inventory point of view (orange ones) and EPANET point of view (blue ones) when it comes to node features.
<p align="center">
  <img width="900" src="https://github.com/Giswater/docs/blob/master/github/img/ws-2face-node.png">
</p>
From the inventory point of view a NODE may be [EXPANSIONTANK, FILTER, FLEXUNION, HYDRANT, JUNCTION, MANHOLE, METER, NETELEMENT, NETSAMPLEPOINT, NETWJOIN, PUMP, REDUCTION, REGISTER, SOURCE, TANK, VALVE, WATERWELL or WTP] .<Br>
From EPANET point of view, a node may be [JUNCTION, TANK, RESERVOIR, INLET (*), SHORTPIPE (*), VALVE or UNDEFINED].<Br>
(*) INLET and SHORTPIPE are new features created on Giswater that fit with real EPA as INLET [TANK or RESERVOIR] and SHORTPIPE [PIPE with short length acting as shutoff-valve].

# **CONNEC FEATURES**
On the image below you can see the difference between the inventory point of view (orange ones) and EPANET point of view (blue ones) when it comes to node features.
<p align="center">
  <img width="900" src="https://github.com/Giswater/docs/blob/master/github/img/ws-2face-connec.png">
</p>
From the inventory point of view a CONNEC may be [GREENTAP, TAP, WJOIN, FOUNTAIN] .<Br>
From EPANET point of view, a node may be [JUNCTION or UNDEFINED].<Br>
