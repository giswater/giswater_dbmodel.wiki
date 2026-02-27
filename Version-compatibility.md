<p>
  Here you can find the version compatibility tables of Giswater working with QGIS, PostgreSQL, EPANET, and SWMM.
</p>

<!-- Table 1: Supported Versions (From / To columns only) -->
<table>
  <thead>
    <tr>
      <th></th>
      <th colspan="2" align="center">QGIS</th>
      <th colspan="6" align="center">POSTGRES</th>
      <th colspan="2" align="center">EPANET</th>
      <th colspan="2" align="center">SWMM</th>
    </tr>
    <tr>
      <th rowspan="2">Giswater Version</th>
      <th align="center">From</th>
      <th align="center">To</th>
      <th colspan="2" align="center">PostgreSQL</th>
      <th colspan="2" align="center">PostGIS</th>
      <th colspan="2" align="center">pgRouting</th>
      <th align="center">From</th>
      <th align="center">To</th>
      <th align="center">From</th>
      <th align="center">To</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">3.5</td>
      <td align="center">3.22</td>
      <td align="center">3.28</td>
      <td align="center">10.x</td>
      <td align="center">15.x</td>
      <td align="center">X</td>
      <td align="center">X</td>
      <td align="center">X</td>
      <td align="center">X</td>
      <td align="center">2</td>
      <td align="center">2.2</td>
      <td align="center">2.0</td>
      <td align="center">5.2</td>
    </tr>
    <tr>
      <td align="center">3.6</td>
      <td align="center">3.34</td>
      <td align="center">3.40</td>
      <td align="center">10.x</td>
      <td align="center">17.x</td>
      <td align="center">X</td>
      <td align="center">X</td>
      <td align="center">X</td>
      <td align="center">X</td>
      <td align="center">2.2</td>
      <td align="center">3.2</td>
      <td align="center">2.0</td>
      <td align="center">5.2</td>
    </tr>
    <tr>
      <td align="center">4.X.Y</td>
      <td align="center">3.40</td>
      <td align="center">3.44</td>
      <td align="center">16.X</td>
      <td align="center">18.X</td>
      <td align="center">3.3</td>
      <td align="center">3.5</td>
      <td align="center">3.8</td>
      <td align="center">3.8</td>
      <td align="center">2.2</td>
      <td align="center">3.2</td>
      <td align="center">2.0</td>
      <td align="center">5.2</td>
    </tr>
  </tbody>
</table>

<p>
    Here the recommended versions of QGIS, PostgreSQL, PostGIS, pgRouting, EPANET, and SWMM.
</p>

<!-- Table 2: Best Column Only -->
<table>
  <thead>
    <tr>
      <th>Giswater Version</th>
      <th align="center">QGIS</th>
      <th align="center">PostgreSQL</th>
      <th align="center">PostGIS</th>
      <th align="center">pgRouting</th>
      <th align="center">EPANET</th>
      <th align="center">SWMM</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">3.5</td>
      <td align="center">3.28</td>
      <td align="center">15.x</td>
      <td align="center">X</td>
      <td align="center">X</td>
      <td align="center">2.2</td>
      <td align="center">5.1 (en-US)</td>
    </tr>
    <tr>
      <td align="center">3.6</td>
      <td align="center">3.40</td>
      <td align="center">17.x</td>
      <td align="center">X</td>
      <td align="center">X</td>
      <td align="center">2.2</td>
      <td align="center">5.1 (en-US)</td>
    </tr>
    <tr>
      <td align="center">4.X.Y (current)</td>
      <td align="center">3.40</td>
      <td align="center">17.X</td>
      <td align="center">3.5</td>
      <td align="center">3.8</td>
      <td align="center">2.2</td>
      <td align="center">5.1 (en-US)</td>
    </tr>
  </tbody>
</table>

<p>
    For Giswater 4.X.Y, it is essential to use pgRouting version 3.8.0 or newer. Most recent PostgreSQL distributions include this version by default; however, some older distributions might not. If your installation does not include pgRouting 3.8.0 or above, you can manually install or upgrade it.
</p>
<p>
    For detailed instructions on installing or updating pgRouting, please refer to the <a href="https://docs.pgrouting.org/3.8/en/pgRouting-installation.html#short-version">official pgRouting installation documentation</a>.
</p>

