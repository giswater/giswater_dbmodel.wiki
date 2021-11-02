# **ARC FEATURES**
On the image below you can see the difference between the inventory point of view (orange ones) and EPANET point of view (blue ones) when it comes to arc features.

<p align="center">
  <img width="500" src="https://github.com/Giswater/docs/blob/master/github/img/ws-2face-arc.png">
</p>
From the inventory point of view an ARC may be [PIPE or VARC].<Br>
From the EPANET point of view an ARC may be [VIRTUALVALVE(*), PIPE, PUMP-IMPORTINP(*), VALVE-IMPORTINP(*) or UNDEFINED].<Br>
(*) VIRTUAL VALVE and IMPORTINP are new epa types created on Giswater in order to manage import inp files (VALVE-IMPORTINP,PUMP-IMPORTINP) and VIRTUALVALVE [VALVE].

# **NODE FEATURES**
On the image below you can see the difference between the inventory point of view (orange ones) and EPANET point of view (blue ones) when it comes to node features.
<p align="center">
  <img width="500" src="https://github.com/Giswater/docs/blob/master/github/img/ws-2face-node.png">
</p>
From the inventory point of view a NODE may be [EXPANSIONTANK, FILTER, FLEXUNION, HYDRANT, JUNCTION, MANHOLE, METER, NETELEMENT, NETSAMPLEPOINT, NETWJOIN, PUMP, REDUCTION, REGISTER, SOURCE, TANK, VALVE, WATERWELL or WTP] .<Br>
From EPANET point of view, a node may be [JUNCTION, TANK, RESERVOIR, INLET (*), SHORTPIPE (*), VALVE or UNDEFINED].<Br>
(*) INLET and SHORTPIPE are new features created on Giswater that fit with real EPA as INLET [TANK or RESERVOIR] and SHORTPIPE [PIPE with short length acting as shutoff-valve].