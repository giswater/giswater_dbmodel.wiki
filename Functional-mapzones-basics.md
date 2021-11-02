**SUPPLY SECTOR (SECTOR)**<br>
Related subgraphs, sectioned at the exit and entrance of any type of tank. It does not account for water storage.

**Goal**:
- Minimum unit for hydraulic calculation since it contains the water supply.

**Outline condition**:
- Entry / exit tanks.
- Closed sectioning valves.
- Impulse.

**Necessary conditions**:
- That one or more nodes of the subgraph contain customer consumption.

**Generic conditions**:
- Flow meters or network meters are not considered.
- Pressure reducing valves and pressure groups are not considered.
- The actual volume of the tanks and the actual configuration of the inputs / outputs are not considered.<br><br>

**MINIMUM SECTOR (MINSECTOR)**<br>
Related subgraphs of the LOW SECTOR graph, sectioned by the shut-off valves.

**Goal**:
- Minimum network affected in case of breakdown.
- Minimum number of clients affected by the supply cut due to the breakdown.
- Breakdown probability calculation.
- Effects on the hydraulic behavior of the network (LOW SECTOR) if the MINIMUM SECTOR is removed from the graph as a result of a breakdown.

**Outline condition**:
- Shut-off valves as disconnection points of the LOW SECTOR graph.<br><br>


**MEASUREMENT SECTOR (DMA)**<br>
Typology according to the frequency (greater or equal) of the flow data. Related subgraphs of the LOW SECTOR graph, sectioned by the flow meters, network meters and tanks understood as a measurement unit.

**Goal**:
- Minimum flow balance unit, between the input / output flow of the DMA sector and the consumption of customers.
- Calculation of losses.

**Outline condition**:
- Flow meters and network meters as disconnection points of the LOW SECTOR graph.
- That one or more nodes of the subgraph contain customer consumption.<br><br>


**PRESSURE SECTOR (PRESSZONE)**<br>
Related subgraphs of the LOW SECTOR graph, sectioned by the pressure modification mechanisms.

**Goal**:
- Calculation of the maximum and minimum static pressure supplied to the clients, a function of the maximum and minimum pressure of the regulating equipment (tank, reducing valve and pressure group) and the level of the connection.
- They take the cadastral data of building heights, calculation of the real maximum and minimum static pressure.
- Calculation of the minimum admissible losses.

**Outline condition**:
- Pressure reducing valves and pressure groups of the network as disconnection points of the LOW SECTOR graph.<br><br>


**QUALITY SECTOR(DQA)**<br>
By type of quality sensor. Related subgraphs, sectioned by the analyzed quality sensors. Accounts the storage.

**Goal**:
- Counts the residence time and the evolution of the quality parameters in sectors with consumption.
- Calculation of the k of decrease of chlorine.
- Time of permanence of the water.

**Boundary conditions**:
- Graph between sensors of the quality parameters analyzed.
- Shut-off valves.

**Necessary conditions**:
- Real volume of the tanks and real configuration of the inputs / outputs.

**Generic conditions**:
- Flow meters or network meters are not considered.
- Pressure reducing valves and pressure groups are not considered.
- Impulses are not considered.
