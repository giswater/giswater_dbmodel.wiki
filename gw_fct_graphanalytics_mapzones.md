***
## Description
"Function to analyze graph of network. Multiple analysis is avaliable. Dynamic analysis to sectorize network using the flow traceability function. (DOCUMENTAR AQUI EL PROTOCOL 13.1 i 13.2)
Before work with this funcion it is mandatory to configurate field graph_delimiter on node_type and field graphconfig on [dma, sector, cat_presszone and dqa] tables"

## Input example
```TSQL
SELECT gw_fct_graphanalytics_mapzones($${
"client":{"device":4, "infoType":1, "lang":"ES"}, 
"form":{}, "feature":{},  
"data":{"parameters":{"graphClass":"DMA", "exploitation": "[1]", "updateFeature":"FALSE", 
"updateMapZone":"0", "debug":"FALSE", "setVisibleLayers":[]}}}$$)
```

## Output example
```yaml
{
  "status": "Accepted",
  "message": {
    "level": 3,
    "text": "Mapzones dynamic analysis done succesfull"
  },
  "version": "3.4.021",
  "body": {
    "form": {},
    "data": {
      "info": {
        "geometryType": "",
        "values": [
          {
            "id": 3744,
            "message": "MAPZONES DYNAMIC SECTORITZATION - DMA"
          },
          {
            "id": 3745,
            "message": "----------------------------------------------------------"
          },
          {
            "id": 3746,
            "message": "Use psectors: "
          },
          {
            "id": 3747,
            "message": "Mapzone constructor method: 0"
          },
          {
            "id": 3748,
            "message": "Update feature mapzone attributes: FALSE"
          },
          {
            "id": 3749,
            "message": ""
          },
          {
            "id": 3750,
            "message": "ERRORS"
          },
          {
            "id": 3751,
            "message": "--------------"
          },
          {
            "id": 3764,
            "message": "OVERLAPED DMAs: Node 113766 is header of DMA-1 (dma1-1d) but it is assigned to DMA -0 (dma1-1d)"
          },
          {
            "id": 3765,
            "message": "OVERLAPED DMAs: Node 1080 is header of DMA-2 (dma1-2d) but it is assigned to DMA -0 (dma1-2d)"
          },
          {
            "id": 3766,
            "message": "OVERLAPED DMAs: Node 1101 is header of DMA-4 (source-1) but it is assigned to DMA -0 (source-1)"
          },
          {
            "id": 3767,
            "message": "OVERLAPED DMAs: Node 1097 is header of DMA-4 (source-1) but it is assigned to DMA -0 (source-1)"
          },
          {
            "id": 3768,
            "message": ""
          },
          {
            "id": 3752,
            "message": "WARNINGS"
          },
          {
            "id": 3753,
            "message": "--------------"
          },
          {
            "id": 3769,
            "message": ""
          },
          {
            "id": 3754,
            "message": "INFO"
          },
          {
            "id": 3755,
            "message": "-------"
          },
          {
            "id": 3756,
            "message": "INFO: DMA for node: 113766 have been processed. ARCS (1), NODES (2), CONNECS (0)"
          },
          {
            "id": 3757,
            "message": "INFO: DMA for node: 1080 have been processed. ARCS (30), NODES (30), CONNECS (62)"
          },
          {
            "id": 3758,
            "message": "INFO: DMA for node: 1101 have been processed. ARCS (3), NODES (3), CONNECS (0)"
          },
          {
            "id": 3759,
            "message": "INFO: DMA for node: 1097 have been processed. ARCS (3), NODES (3), CONNECS (0)"
          },
          {
            "id": 3760,
            "message": "INFO: Mapzone attribute on arc/node/connec features keeps same value previous function. Nothing have been updated by this process"
          },
          {
            "id": 3761,
            "message": "INFO: To see results you can query using this values (XX): SECTOR:130, DQA:144, DMA:145, PRESSZONE:146, STATICPRESSURE:147 "
          },
          {
            "id": 3762,
            "message": "SELECT * FROM anl_arc WHERE fid = (XX) AND cur_user=current_user;"
          },
          {
            "id": 3763,
            "message": "SELECT * FROM anl_node WHERE fid = (XX) AND cur_user=current_user;"
          },
          {
            "id": 3770,
            "message": ""
          }
        ]
      },
      "setVisibleLayers": [
        "v_edit_dma"
      ],
      "setStyle": "Mapzones",
      "point": {
        "geometryType": "Point",
        "qmlPath": "",
        "features": [
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419338.183453726,
                4576601.51977007
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3244"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419335.826431534,
                4576598.2199918
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3245"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419186.741909357,
                4576719.52475322
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3015"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419524.856739112,
                4576483.19708824
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3203"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419521.556925164,
                4576480.84011604
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3202"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419272.329272586,
                4576661.25580423
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3300"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419268.70364381,
                4576695.45756903
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3302"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419309.189831814,
                4576649.17037498
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3301"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419469.703046779,
                4576488.85430087
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3236"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419369.295827838,
                4576602.93373197
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3246"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419366.938755721,
                4576593.03436135
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3249"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419363.638977432,
                4576595.3913837
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3248"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419372.595606126,
                4576600.57670962
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3247"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419239.189302656,
                4576566.16556338
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3268"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419280.201036612,
                4576563.80825441
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3266"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419243.432075975,
                4576589.73550384
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3263"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419257.573552967,
                4576522.79667386
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3271"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419240.131780602,
                4576523.73960533
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3270"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419238.717771265,
                4576548.72378716
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3269"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419278.78670633,
                4576546.36648535
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3267"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419234.946190567,
                4576497.81267475
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3278"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419275.01532533,
                4576521.85374239
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3272"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419378.72349937,
                4576560.97910889
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3251"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419381.08052156,
                4576564.27888716
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3250"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419372.595360067,
                4576568.05014728
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3253"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419375.423778137,
                4576570.87852251
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3252"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419470.6454463,
                4576436.05755477
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3198"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419505.529226347,
                4576465.28405585
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3201"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419473.945263813,
                4576438.88592642
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3199"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419502.229415965,
                4576463.39848311
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3200"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419331.583900713,
                4576606.70521422
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3242"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419329.698277968,
                4576603.40543237
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3243"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419297.64273052,
                4576552.49453494
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3260"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419276.430022917,
                4576587.84965524
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3265"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419260.402448892,
                4576588.79257596
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3264"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419299.057046538,
                4576568.05070618
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3259"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419334.411794571,
                4576540.23786967
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3254"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419375.423328822,
                4576511.48219125
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3228"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419334.411651931,
                4576521.3818915
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3255"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419374.480262487,
                4576476.12723932
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3230"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419374.951793871,
                4576493.56901556
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3229"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419316.027298206,
                4576551.08019685
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3256"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419275.957931659,
                4576496.39816468
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3273"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419353.738790288,
                4576489.79798115
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3225"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419302.827318519,
                4576445.95821882
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3219"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419320.740340563,
                4576425.21650666
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3221"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419320.740493893,
                4576445.48668322
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3220"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419275.486400273,
                4576478.95638845
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3274"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419295.756690553,
                4576494.04101693
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3262"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419314.141393747,
                4576510.5398581
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3258"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419315.084345976,
                4576530.81002748
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3257"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419352.324335207,
                4576455.85723117
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3227"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419353.738654784,
                4576471.88480187
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3226"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419296.228218373,
                4576511.0113937
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3261"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419206.753309244,
                4576681.00209468
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3017"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419198.248465332,
                4576697.51180494
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3016"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419518.728885078,
                4576527.98008301
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3239"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419447.076529527,
                4576575.59197248
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3241"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419461.21843444,
                4576565.22107701
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3240"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419431.048730852,
                4576546.83672757
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3238"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419428.220355574,
                4576549.6651458
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3237"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                419470.646023964,
                4576512.42426644
              ]
            },
            "properties": {
              "dma_id": 2,
              "connec_id": "3235"
            }
          }
        ]
      },
      "line": {
        "geometryType": "LineString",
        "qmlPath": "",
        "features": [
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419261.386324944,
                  4576878.71325297
                ],
                [
                  419263.271770969,
                  4576876.87737379
                ]
              ]
            },
            "properties": {
              "arc_id": "113906",
              "dma_id": 1
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419226.243435,
                  4576719.84183
                ],
                [
                  419226.587258119,
                  4576722.16989012
                ]
              ]
            },
            "properties": {
              "arc_id": "2213",
              "dma_id": 2
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419568.981627033,
                  4576470.27782465
                ],
                [
                  419556.49239,
                  4576478.49768
                ]
              ]
            },
            "properties": {
              "arc_id": "2208",
              "dma_id": 2
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419333.576486061,
                  4576622.32941266
                ],
                [
                  419337.286443227,
                  4576622.70708354
                ]
              ]
            },
            "properties": {
              "arc_id": "2108",
              "dma_id": 2
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419330.065768475,
                  4576622.03127163
                ],
                [
                  419333.576486061,
                  4576622.32941266
                ]
              ]
            },
            "properties": {
              "arc_id": "2107",
              "dma_id": 2
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419500.15151319,
                  4576495.21133252
                ],
                [
                  419498.126607889,
                  4576493.43060482
                ]
              ]
            },
            "properties": {
              "arc_id": "2104",
              "dma_id": 2
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419182.491195093,
                  4576760.14227546
                ],
                [
                  419222.16146385,
                  4576733.34085528
                ],
                [
                  419222.228439681,
                  4576733.28701144
                ],
                [
                  419222.391272681,
                  4576733.1527802
                ],
                [
                  419222.551738223,
                  4576733.01572757
                ],
                [
                  419222.709787428,
                  4576732.87589531
                ],
                [
                  419222.865372151,
                  4576732.733326
                ],
                [
                  419223.018445001,
                  4576732.58806308
                ],
                [
                  419223.168959349,
                  4576732.4401508
                ],
                [
                  419223.316869348,
                  4576732.2896342
                ],
                [
                  419223.462129944,
                  4576732.13655915
                ],
                [
                  419223.604696887,
                  4576731.98097226
                ],
                [
                  419223.744526751,
                  4576731.82292093
                ],
                [
                  419223.881576943,
                  4576731.66245331
                ],
                [
                  419224.015805715,
                  4576731.49961827
                ],
                [
                  419224.14717218,
                  4576731.33446542
                ],
                [
                  419224.275636323,
                  4576731.16704506
                ],
                [
                  419224.401159013,
                  4576730.99740819
                ],
                [
                  419224.523702013,
                  4576730.82560648
                ],
                [
                  419224.643227996,
                  4576730.65169227
                ],
                [
                  419224.759700553,
                  4576730.47571853
                ],
                [
                  419224.873084206,
                  4576730.29773887
                ],
                [
                  419224.983344417,
                  4576730.11780749
                ],
                [
                  419225.090447599,
                  4576729.93597922
                ],
                [
                  419225.194361128,
                  4576729.75230943
                ],
                [
                  419225.295053351,
                  4576729.56685407
                ],
                [
                  419225.392493596,
                  4576729.37966964
                ],
                [
                  419225.486652181,
                  4576729.19081315
                ],
                [
                  419225.577500426,
                  4576729.00034213
                ],
                [
                  419225.665010656,
                  4576728.8083146
                ],
                [
                  419225.749156216,
                  4576728.61478905
                ],
                [
                  419225.829911474,
                  4576728.41982443
                ],
                [
                  419225.90725183,
                  4576728.22348014
                ],
                [
                  419225.981153727,
                  4576728.02581597
                ],
                [
                  419226.051594653,
                  4576727.82689215
                ],
                [
                  419226.118553151,
                  4576727.62676925
                ],
                [
                  419226.182008825,
                  4576727.42550825
                ],
                [
                  419226.241942346,
                  4576727.22317045
                ],
                [
                  419226.298335457,
                  4576727.01981748
                ],
                [
                  419226.35117098,
                  4576726.81551129
                ],
                [
                  419226.400432822,
                  4576726.61031411
                ],
                [
                  419226.446105977,
                  4576726.40428844
                ],
                [
                  419226.488176531,
                  4576726.19749704
                ],
                [
                  419226.526631671,
                  4576725.99000291
                ],
                [
                  419226.561459682,
                  4576725.78186925
                ],
                [
                  419226.592649955,
                  4576725.57315945
                ],
                [
                  419226.62019299,
                  4576725.36393709
                ],
                [
                  419226.644080396,
                  4576725.15426591
                ],
                [
                  419226.664304898,
                  4576724.94420977
                ],
                [
                  419226.680860334,
                  4576724.73383266
                ],
                [
                  419226.693741662,
                  4576724.52319865
                ],
                [
                  419226.702944957,
                  4576724.31237192
                ],
                [
                  419226.708467418,
                  4576724.10141668
                ],
                [
                  419226.71030736,
                  4576723.89039718
                ],
                [
                  419226.708464225,
                  4576723.67937772
                ],
                [
                  419226.702938572,
                  4576723.46842256
                ],
                [
                  419226.693732086,
                  4576723.25759596
                ],
                [
                  419226.680847572,
                  4576723.04696215
                ],
                [
                  419226.664288952,
                  4576722.83658529
                ],
                [
                  419226.644061272,
                  4576722.62652946
                ],
                [
                  419226.587258119,
                  4576722.16989012
                ]
              ]
            },
            "properties": {
              "arc_id": "2101",
              "dma_id": 2
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419556.49239,
                  4576478.49768
                ],
                [
                  419539.430155436,
                  4576489.72727589
                ],
                [
                  419539.367897254,
                  4576489.76797892
                ],
                [
                  419539.189008775,
                  4576489.88194536
                ],
                [
                  419539.008158553,
                  4576489.99277241
                ],
                [
                  419538.825401677,
                  4576490.10042631
                ],
                [
                  419538.640793816,
                  4576490.20487426
                ],
                [
                  419538.454391204,
                  4576490.30608445
                ],
                [
                  419538.266250621,
                  4576490.40402606
                ],
                [
                  419538.076429376,
                  4576490.49866924
                ],
                [
                  419537.88498529,
                  4576490.58998518
                ],
                [
                  419537.691976679,
                  4576490.67794604
                ],
                [
                  419537.497462337,
                  4576490.76252504
                ],
                [
                  419537.301501512,
                  4576490.84369642
                ],
                [
                  419537.104153898,
                  4576490.92143544
                ],
                [
                  419536.905479608,
                  4576490.99571844
                ],
                [
                  419536.70553916,
                  4576491.06652277
                ],
                [
                  419536.504393458,
                  4576491.13382688
                ],
                [
                  419536.302103773,
                  4576491.19761027
                ],
                [
                  419536.098731724,
                  4576491.2578535
                ],
                [
                  419535.894339261,
                  4576491.31453822
                ],
                [
                  419535.688988643,
                  4576491.36764716
                ],
                [
                  419535.482742422,
                  4576491.41716416
                ],
                [
                  419535.275663423,
                  4576491.46307412
                ],
                [
                  419535.067814724,
                  4576491.50536306
                ],
                [
                  419534.859259637,
                  4576491.5440181
                ],
                [
                  419534.650061691,
                  4576491.57902746
                ],
                [
                  419534.44028461,
                  4576491.61038049
                ],
                [
                  419534.229992293,
                  4576491.63806763
                ],
                [
                  419534.019248797,
                  4576491.66208044
                ],
                [
                  419533.808118318,
                  4576491.68241161
                ],
                [
                  419533.596665167,
                  4576491.69905495
                ],
                [
                  419533.384953755,
                  4576491.71200539
                ],
                [
                  419533.173048571,
                  4576491.72125898
                ],
                [
                  419532.961014165,
                  4576491.72681291
                ],
                [
                  419532.748915123,
                  4576491.72866548
                ],
                [
                  419532.536816053,
                  4576491.72681614
                ],
                [
                  419532.324781562,
                  4576491.72126543
                ],
                [
                  419532.112876239,
                  4576491.71201506
                ],
                [
                  419531.901164631,
                  4576491.69906784
                ],
                [
                  419531.689711228,
                  4576491.68242771
                ],
                [
                  419531.478580441,
                  4576491.66209975
                ],
                [
                  419531.267836583,
                  4576491.63809014
                ],
                [
                  419531.057543847,
                  4576491.6104062
                ],
                [
                  419530.847766291,
                  4576491.57905636
                ],
                [
                  419530.638567815,
                  4576491.54405018
                ],
                [
                  419530.430012144,
                  4576491.50539831
                ],
                [
                  419530.222162805,
                  4576491.46311253
                ],
                [
                  419530.015083111,
                  4576491.41720571
                ],
                [
                  419529.808836141,
                  4576491.36769185
                ],
                [
                  419529.60348472,
                  4576491.31458603
                ],
                [
                  419529.399091399,
                  4576491.25790442
                ],
                [
                  419529.195718439,
                  4576491.19766428
                ],
                [
                  419528.993427789,
                  4576491.13388397
                ],
                [
                  419528.792281069,
                  4576491.06658291
                ],
                [
                  419528.59233955,
                  4576490.99578162
                ],
                [
                  419528.393664136,
                  4576490.92150164
                ],
                [
                  419528.196315345,
                  4576490.84376562
                ],
                [
                  419528.000353293,
                  4576490.76259722
                ],
                [
                  419527.805837671,
                  4576490.67802117
                ],
                [
                  419527.612827729,
                  4576490.59006324
                ],
                [
                  419527.421382262,
                  4576490.49875023
                ],
                [
                  419527.231559585,
                  4576490.40410993
                ],
                [
                  419527.04341752,
                  4576490.30617118
                ],
                [
                  419526.857013377,
                  4576490.20496382
                ],
                [
                  419526.672403936,
                  4576490.10051867
                ],
                [
                  419526.489645431,
                  4576489.99286755
                ],
                [
                  419526.308793533,
                  4576489.88204325
                ],
                [
                  419526.12990333,
                  4576489.76807953
                ],
                [
                  419525.953029314,
                  4576489.6510111
                ],
                [
                  419525.778225362,
                  4576489.53087362
                ],
                [
                  419525.605544723,
                  4576489.40770369
                ],
                [
                  419525.435039995,
                  4576489.28153883
                ],
                [
                  419525.266763116,
                  4576489.15241747
                ],
                [
                  419525.100765345,
                  4576489.02037893
                ],
                [
                  419524.98475038,
                  4576488.92524162
                ],
                [
                  419524.43246714,
                  4576488.44256104
                ]
              ]
            },
            "properties": {
              "arc_id": "2095",
              "dma_id": 2
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419252.540143632,
                  4576704.95595765
                ],
                [
                  419250.457072166,
                  4576704.02001822
                ],
                [
                  419249.003435889,
                  4576702.99183646
                ],
                [
                  419248.187981392,
                  4576702.21183651
                ],
                [
                  419247.407981438,
                  4576701.07729112
                ],
                [
                  419246.698890571,
                  4576699.30456395
                ],
                [
                  419244.607072514,
                  4576687.74638282
                ]
              ]
            },
            "properties": {
              "arc_id": "2094",
              "dma_id": 2
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419179.660123743,
                  4576769.86075793
                ],
                [
                  419185.415132987,
                  4576766.06671218
                ],
                [
                  419180.903268978,
                  4576761.21508581
                ]
              ]
            },
            "properties": {
              "arc_id": "2092",
              "dma_id": 2
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419524.43246714,
                  4576488.44256104
                ],
                [
                  419515.511351095,
                  4576480.64574749
                ]
              ]
            },
            "properties": {
              "arc_id": "2089",
              "dma_id": 2
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419252.540143632,
                  4576704.95595765
                ],
                [
                  419252.775708757,
                  4576705.02985706
                ],
                [
                  419253.059069677,
                  4576705.11379005
                ],
                [
                  419253.343852273,
                  4576705.19276492
                ],
                [
                  419253.629969797,
                  4576705.26675763
                ],
                [
                  419253.917335095,
                  4576705.33574562
                ],
                [
                  419254.205860632,
                  4576705.3997079
                ],
                [
                  419254.495458521,
                  4576705.45862496
                ],
                [
                  419254.786040548,
                  4576705.51247887
                ],
                [
                  419255.077518198,
                  4576705.56125323
                ],
                [
                  419255.369802685,
                  4576705.60493317
                ],
                [
                  419255.662804976,
                  4576705.64350539
                ],
                [
                  419255.956435819,
                  4576705.67695813
                ],
                [
                  419256.250605772,
                  4576705.70528123
                ],
                [
                  419256.545225228,
                  4576705.72846603
                ],
                [
                  419256.840204442,
                  4576705.74650548
                ],
                [
                  419257.135453562,
                  4576705.75939409
                ],
                [
                  419257.430882651,
                  4576705.76712792
                ],
                [
                  419257.726401719,
                  4576705.76970463
                ],
                [
                  419258.021920748,
                  4576705.76712343
                ],
                [
                  419258.317349721,
                  4576705.7593851
                ],
                [
                  419258.612598645,
                  4576705.74649201
                ],
                [
                  419258.907577587,
                  4576705.72844807
                ],
                [
                  419259.202196691,
                  4576705.70525879
                ],
                [
                  419259.496366216,
                  4576705.67693123
                ],
                [
                  419259.789996553,
                  4576705.64347402
                ],
                [
                  419260.08299826,
                  4576705.60489735
                ],
                [
                  419260.375282086,
                  4576705.56121297
                ],
                [
                  419260.666758998,
                  4576705.51243418
                ],
                [
                  419260.95734021,
                  4576705.45857585
                ],
                [
                  419261.246937208,
                  4576705.39965439
                ],
                [
                  419261.535461777,
                  4576705.33568773
                ],
                [
                  419261.822826031,
                  4576705.26669536
                ],
                [
                  419262.108942435,
                  4576705.19269831
                ],
                [
                  419262.393723836,
                  4576705.1137191
                ],
                [
                  419262.677083486,
                  4576705.02978181
                ],
                [
                  419262.958935072,
                  4576704.94091199
                ],
                [
                  419263.239192738,
                  4576704.84713672
                ],
                [
                  419263.517771116,
                  4576704.74848456
                ],
                [
                  419263.794585348,
                  4576704.64498556
                ],
                [
                  419264.069551113,
                  4576704.53667125
                ],
                [
                  419264.342584654,
                  4576704.42357462
                ],
                [
                  419264.613602803,
                  4576704.30573013
                ],
                [
                  419264.882523004,
                  4576704.18317366
                ],
                [
                  419265.149263343,
                  4576704.05594256
                ],
                [
                  419265.413742567,
                  4576703.92407557
                ],
                [
                  419265.675880114,
                  4576703.78761287
                ],
                [
                  419265.935596133,
                  4576703.64659602
                ],
                [
                  419266.192811513,
                  4576703.50106798
                ],
                [
                  419266.284614628,
                  4576703.44767995
                ],
                [
                  419267.088927695,
                  4576702.9481538
                ],
                [
                  419269.620686112,
                  4576701.33521876
                ],
                [
                  419272.123909334,
                  4576699.6783441
                ],
                [
                  419274.597834855,
                  4576697.97803453
                ],
                [
                  419277.041709093,
                  4576696.23480797
                ],
                [
                  419279.454787621,
                  4576694.44919542
                ],
                [
                  419281.836335391,
                  4576692.6217408
                ],
                [
                  419284.185626961,
                  4576690.75300078
                ],
                [
                  419286.501946715,
                  4576688.84354458
                ],
                [
                  419288.784589078,
                  4576686.89395384
                ],
                [
                  419289.157006834,
                  4576686.56927077
                ],
                [
                  419332.800816531,
                  4576647.9080979
                ],
                [
                  419332.81270641,
                  4576647.89493511
                ],
                [
                  419332.876740842,
                  4576647.82255624
                ],
                [
                  419332.939502335,
                  4576647.74907085
                ],
                [
                  419333.000971772,
                  4576647.6745013
                ],
                [
                  419333.061130429,
                  4576647.59887033
                ],
                [
                  419333.119959982,
                  4576647.52220096
                ],
                [
                  419333.177442509,
                  4576647.44451655
                ],
                [
                  419333.233560502,
                  4576647.36584076
                ],
                [
                  419333.288296866,
                  4576647.28619756
                ],
                [
                  419333.341634928,
                  4576647.20561121
                ],
                [
                  419333.393558441,
                  4576647.12410626
                ],
                [
                  419333.444051588,
                  4576647.04170753
                ],
                [
                  419333.493098988,
                  4576646.95844013
                ],
                [
                  419333.540685702,
                  4576646.8743294
                ],
                [
                  419333.586797234,
                  4576646.78940099
                ],
                [
                  419333.631419537,
                  4576646.70368076
                ],
                [
                  419333.674539021,
                  4576646.61719481
                ],
                [
                  419333.716142548,
                  4576646.5299695
                ],
                [
                  419333.756217449,
                  4576646.44203139
                ],
                [
                  419333.794751513,
                  4576646.35340728
                ],
                [
                  419333.831733005,
                  4576646.26412414
                ],
                [
                  419333.867150659,
                  4576646.17420919
                ],
                [
                  419333.900993687,
                  4576646.08368981
                ],
                [
                  419333.933251779,
                  4576645.99259358
                ],
                [
                  419333.963915109,
                  4576645.90094824
                ],
                [
                  419333.992974338,
                  4576645.8087817
                ],
                [
                  419334.020420613,
                  4576645.71612206
                ],
                [
                  419334.046245574,
                  4576645.62299752
                ],
                [
                  419334.070441354,
                  4576645.52943645
                ],
                [
                  419334.093000584,
                  4576645.43546736
                ],
                [
                  419334.113916391,
                  4576645.34111887
                ],
                [
                  419334.133182405,
                  4576645.24641973
                ],
                [
                  419334.150792756,
                  4576645.15139876
                ],
                [
                  419334.16674208,
                  4576645.05608492
                ],
                [
                  419334.18102552,
                  4576644.96050725
                ],
                [
                  419334.193638724,
                  4576644.86469485
                ],
                [
                  419334.204577849,
                  4576644.76867692
                ],
                [
                  419334.213839565,
                  4576644.67248269
                ],
                [
                  419334.22142105,
                  4576644.57614148
                ],
                [
                  419334.227319993,
                  4576644.47968262
                ],
                [
                  419334.2315346,
                  4576644.38313551
                ],
                [
                  419334.234063584,
                  4576644.28652954
                ],
                [
                  419334.234906178,
                  4576644.18989415
                ],
                [
                  419334.234062122,
                  4576644.09325878
                ],
                [
                  419334.231531676,
                  4576643.99665285
                ],
                [
                  419334.227315609,
                  4576643.9001058
                ],
                [
                  419334.221415206,
                  4576643.80364703
                ],
                [
                  419334.213832263,
                  4576643.70730593
                ],
                [
                  419334.204569092,
                  4576643.61111185
                ],
                [
                  419334.193628514,
                  4576643.51509408
                ],
                [
                  419334.18101386,
                  4576643.41928187
                ],
                [
                  419334.166728975,
                  4576643.32370442
                ],
                [
                  419334.150778208,
                  4576643.22839082
                ],
                [
                  419334.133166419,
                  4576643.13337012
                ],
                [
                  419334.113898973,
                  4576643.03867127
                ],
                [
                  419334.092981738,
                  4576642.9443231
                ],
                [
                  419334.070421087,
                  4576642.85035435
                ],
                [
                  419334.046223891,
                  4576642.75679366
                ],
                [
                  419334.020397521,
                  4576642.66366951
                ],
                [
                  419333.992949844,
                  4576642.57101028
                ],
                [
                  419333.963889221,
                  4576642.47884418
                ],
                [
                  419333.933224503,
                  4576642.38719931
                ],
                [
                  419333.900965033,
                  4576642.29610357
                ],
                [
                  419333.867120636,
                  4576642.2055847
                ],
                [
                  419333.831701622,
                  4576642.11567029
                ],
                [
                  419333.794718779,
                  4576642.02638772
                ],
                [
                  419333.756183373,
                  4576641.93776419
                ],
                [
                  419333.716107143,
                  4576641.84982669
                ],
                [
                  419333.674502295,
                  4576641.76260201
                ],
                [
                  419333.631381503,
                  4576641.67611672
                ],
                [
                  419333.586757903,
                  4576641.59039716
                ],
                [
                  419333.540645086,
                  4576641.50546945
                ],
                [
                  419333.493057099,
                  4576641.42135945
                ],
                [
                  419333.444008439,
                  4576641.33809279
                ],
                [
                  419333.393514045,
                  4576641.25569483
                ],
                [
                  419333.341589299,
                  4576641.17419067
                ],
                [
                  419333.288250018,
                  4576641.09360513
                ],
                [
                  419333.233512449,
                  4576641.01396276
                ],
                [
                  419333.177393266,
                  4576640.93528783
                ],
                [
                  419333.119909563,
                  4576640.85760429
                ],
                [
                  419333.061078851,
                  4576640.78093582
                ],
                [
                  419333.000919049,
                  4576640.70530576
                ],
                [
                  419332.939448483,
                  4576640.63073715
                ],
                [
                  419332.876685878,
                  4576640.55725271
                ],
                [
                  419332.812650352,
                  4576640.48487482
                ],
                [
                  419332.74736141,
                  4576640.41362552
                ],
                [
                  419332.68083894,
                  4576640.34352653
                ],
                [
                  419332.613103206,
                  4576640.27459919
                ],
                [
                  419332.544174841,
                  4576640.2068645
                ],
                [
                  419332.47407484,
                  4576640.14034309
                ],
                [
                  419332.402824557,
                  4576640.07505523
                ],
                [
                  419332.330445695,
                  4576640.0110208
                ],
                [
                  419332.256960303,
                  4576639.9482593
                ],
                [
                  419332.182390763,
                  4576639.88678987
                ],
                [
                  419332.106759791,
                  4576639.82663121
                ],
                [
                  419332.030090425,
                  4576639.76780166
                ],
                [
                  419331.952406018,
                  4576639.71031914
                ],
                [
                  419331.873730235,
                  4576639.65420115
                ],
                [
                  419331.79408704,
                  4576639.59946479
                ],
                [
                  419331.713500694,
                  4576639.54612672
                ],
                [
                  419331.631995745,
                  4576639.49420321
                ],
                [
                  419331.549597019,
                  4576639.44371007
                ],
                [
                  419331.466329615,
                  4576639.39466267
                ],
                [
                  419331.382218898,
                  4576639.34707596
                ],
                [
                  419331.29729049,
                  4576639.30096443
                ],
                [
                  419331.211570259,
                  4576639.25634213
                ],
                [
                  419331.125084317,
                  4576639.21322265
                ],
                [
                  419330.663518675,
                  4576639.01351665
                ],
                [
                  419330.663518675,
                  4576639.01351665
                ],
                [
                  419330.663518675,
                  4576639.01351665
                ],
                [
                  419330.663518675,
                  4576639.01351665
                ],
                [
                  419330.663518675,
                  4576639.01351665
                ]
              ]
            },
            "properties": {
              "arc_id": "2071",
              "dma_id": 2
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419226.587258119,
                  4576722.16989012
                ],
                [
                  419252.540143632,
                  4576704.95595765
                ]
              ]
            },
            "properties": {
              "arc_id": "2070",
              "dma_id": 2
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419180.903268978,
                  4576761.21508581
                ],
                [
                  419182.491195093,
                  4576760.14227546
                ]
              ]
            },
            "properties": {
              "arc_id": "2069",
              "dma_id": 2
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419179.431749503,
                  4576762.20869462
                ],
                [
                  419180.903268978,
                  4576761.21508581
                ]
              ]
            },
            "properties": {
              "arc_id": "2068",
              "dma_id": 2
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419498.126607889,
                  4576493.43060482
                ],
                [
                  419452.273624802,
                  4576453.10690313
                ]
              ]
            },
            "properties": {
              "arc_id": "2037",
              "dma_id": 2
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419337.286443227,
                  4576622.70708354
                ],
                [
                  419340.715017591,
                  4576623.05610986
                ],
                [
                  419341.335438667,
                  4576623.11482361
                ],
                [
                  419342.099533382,
                  4576623.17495332
                ],
                [
                  419342.86456113,
                  4576623.22173859
                ],
                [
                  419343.630288876,
                  4576623.25516516
                ],
                [
                  419344.396483373,
                  4576623.27522284
                ],
                [
                  419345.16291123,
                  4576623.28190553
                ],
                [
                  419345.929338985,
                  4576623.27521119
                ],
                [
                  419346.695533178,
                  4576623.25514186
                ],
                [
                  419347.461260419,
                  4576623.22170366
                ],
                [
                  419348.226287459,
                  4576623.17490676
                ],
                [
                  419348.990381263,
                  4576623.11476543
                ],
                [
                  419349.753309082,
                  4576623.04129798
                ],
                [
                  419350.51483852,
                  4576622.9545268
                ],
                [
                  419351.274737608,
                  4576622.85447831
                ],
                [
                  419352.032774874,
                  4576622.74118299
                ],
                [
                  419352.788719411,
                  4576622.61467535
                ],
                [
                  419353.542340951,
                  4576622.47499393
                ],
                [
                  419354.293409936,
                  4576622.32218127
                ],
                [
                  419355.04169758,
                  4576622.15628392
                ],
                [
                  419355.78697595,
                  4576621.97735243
                ],
                [
                  419356.529018025,
                  4576621.78544128
                ],
                [
                  419357.267597772,
                  4576621.58060894
                ],
                [
                  419358.002490214,
                  4576621.36291781
                ],
                [
                  419358.733471494,
                  4576621.13243418
                ],
                [
                  419359.46031895,
                  4576620.88922828
                ],
                [
                  419360.182811174,
                  4576620.63337419
                ],
                [
                  419360.900728091,
                  4576620.36494983
                ],
                [
                  419361.613851015,
                  4576620.08403698
                ],
                [
                  419362.321962723,
                  4576619.7907212
                ],
                [
                  419363.024847515,
                  4576619.48509184
                ],
                [
                  419363.722291288,
                  4576619.167242
                ],
                [
                  419364.414081593,
                  4576618.83726849
                ],
                [
                  419365.100007703,
                  4576618.49527184
                ],
                [
                  419365.779860679,
                  4576618.14135622
                ],
                [
                  419366.453433432,
                  4576617.77562942
                ],
                [
                  419366.793280585,
                  4576617.58527048
                ],
                [
                  419389.044426513,
                  4576598.57246957
                ],
                [
                  419405.222522544,
                  4576584.09124339
                ],
                [
                  419415.407563007,
                  4576573.33585197
                ]
              ]
            },
            "properties": {
              "arc_id": "2035",
              "dma_id": 2
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419333.576486061,
                  4576622.32941266
                ],
                [
                  419244.607072514,
                  4576687.74638282
                ]
              ]
            },
            "properties": {
              "arc_id": "2034",
              "dma_id": 2
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419228.174990136,
                  4576559.83111349
                ],
                [
                  419229.888871784,
                  4576596.06176457
                ],
                [
                  419229.894088359,
                  4576596.1386471
                ],
                [
                  419229.919538149,
                  4576596.46198608
                ],
                [
                  419229.950627105,
                  4576596.78483164
                ],
                [
                  419229.987345759,
                  4576597.10708546
                ],
                [
                  419230.029682925,
                  4576597.42864936
                ],
                [
                  419230.077625706,
                  4576597.74942541
                ],
                [
                  419230.1311595,
                  4576598.06931588
                ],
                [
                  419230.190267998,
                  4576598.38822334
                ],
                [
                  419230.254933197,
                  4576598.70605064
                ],
                [
                  419230.325135397,
                  4576599.02270097
                ],
                [
                  419230.400853216,
                  4576599.33807788
                ],
                [
                  419230.482063589,
                  4576599.65208529
                ],
                [
                  419230.568741778,
                  4576599.96462756
                ],
                [
                  419230.66086138,
                  4576600.27560949
                ],
                [
                  419230.758394335,
                  4576600.58493635
                ],
                [
                  419230.861310932,
                  4576600.8925139
                ],
                [
                  419230.969579824,
                  4576601.19824847
                ],
                [
                  419231.08316803,
                  4576601.50204692
                ],
                [
                  419231.20204095,
                  4576601.80381672
                ],
                [
                  419231.326162374,
                  4576602.10346593
                ],
                [
                  419231.455494494,
                  4576602.40090329
                ],
                [
                  419231.589997913,
                  4576602.69603819
                ],
                [
                  419231.729631661,
                  4576602.98878073
                ],
                [
                  419231.874353204,
                  4576603.27904174
                ],
                [
                  419232.024118458,
                  4576603.56673281
                ],
                [
                  419232.178881804,
                  4576603.85176629
                ],
                [
                  419232.338596099,
                  4576604.13405537
                ],
                [
                  419232.503212692,
                  4576604.41351405
                ],
                [
                  419232.67268144,
                  4576604.69005721
                ],
                [
                  419232.84695072,
                  4576604.96360062
                ],
                [
                  419233.02596745,
                  4576605.23406095
                ],
                [
                  419233.209677097,
                  4576605.50135581
                ],
                [
                  419233.398023704,
                  4576605.76540379
                ],
                [
                  419233.590949897,
                  4576606.02612445
                ],
                [
                  419233.788396909,
                  4576606.28343837
                ],
                [
                  419233.990304597,
                  4576606.53726718
                ],
                [
                  419234.196611456,
                  4576606.78753355
                ],
                [
                  419234.407254645,
                  4576607.03416125
                ],
                [
                  419234.622169998,
                  4576607.27707517
                ],
                [
                  419234.841292051,
                  4576607.51620129
                ],
                [
                  419235.064554058,
                  4576607.75146679
                ],
                [
                  419235.291888009,
                  4576607.98279999
                ],
                [
                  419235.523224658,
                  4576608.21013044
                ],
                [
                  419235.758493536,
                  4576608.43338888
                ],
                [
                  419235.997622979,
                  4576608.65250731
                ],
                [
                  419236.240540145,
                  4576608.86741899
                ],
                [
                  419236.48717104,
                  4576609.07805844
                ],
                [
                  419236.737440537,
                  4576609.2843615
                ],
                [
                  419236.991272402,
                  4576609.48626535
                ],
                [
                  419237.248589315,
                  4576609.68370846
                ],
                [
                  419237.509312895,
                  4576609.8766307
                ],
                [
                  419237.773363724,
                  4576610.06497331
                ],
                [
                  419238.040661367,
                  4576610.24867891
                ],
                [
                  419238.311124405,
                  4576610.42769154
                ],
                [
                  419238.584670451,
                  4576610.60195667
                ],
                [
                  419238.861216181,
                  4576610.77142123
                ],
                [
                  419239.140677357,
                  4576610.93603359
                ],
                [
                  419239.42296885,
                  4576611.0957436
                ],
                [
                  419239.708004674,
                  4576611.25050263
                ],
                [
                  419239.995698003,
                  4576611.40026352
                ],
                [
                  419240.285961203,
                  4576611.54498067
                ],
                [
                  419240.578705857,
                  4576611.68460998
                ],
                [
                  419240.873842792,
                  4576611.81910892
                ],
                [
                  419241.171282107,
                  4576611.94843654
                ],
                [
                  419241.470933198,
                  4576612.07255342
                ],
                [
                  419241.77270479,
                  4576612.19142176
                ],
                [
                  419242.076504959,
                  4576612.30500536
                ],
                [
                  419242.382241165,
                  4576612.41326962
                ],
                [
                  419242.689820278,
                  4576612.51618155
                ],
                [
                  419242.999148607,
                  4576612.61370982
                ],
                [
                  419243.310131926,
                  4576612.70582471
                ],
                [
                  419243.622675508,
                  4576612.79249816
                ],
                [
                  419243.936684148,
                  4576612.87370377
                ],
                [
                  419244.252062196,
                  4576612.94941681
                ],
                [
                  419244.568713586,
                  4576613.01961421
                ],
                [
                  419244.886541862,
                  4576613.08427459
                ],
                [
                  419245.205450211,
                  4576613.14337825
                ],
                [
                  419245.52534149,
                  4576613.19690719
                ],
                [
                  419245.562756976,
                  4576613.20279385
                ],
                [
                  419254.369012561,
                  4576614.16115991
                ]
              ]
            },
            "properties": {
              "arc_id": "2032",
              "dma_id": 2
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419224.996532942,
                  4576488.8575831
                ],
                [
                  419228.174990136,
                  4576559.83111349
                ]
              ]
            },
            "properties": {
              "arc_id": "2031",
              "dma_id": 2
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419373.06398809,
                  4576526.69401549
                ],
                [
                  419380.54829817,
                  4576535.22409184
                ],
                [
                  419412.569337197,
                  4576571.76760275
                ],
                [
                  419412.61217956,
                  4576571.81583462
                ],
                [
                  419412.668477737,
                  4576571.87727236
                ],
                [
                  419412.725839576,
                  4576571.93771821
                ],
                [
                  419412.784247604,
                  4576571.99715375
                ],
                [
                  419412.843684029,
                  4576572.05556088
                ],
                [
                  419412.904130747,
                  4576572.11292181
                ],
                [
                  419412.965569345,
                  4576572.16921905
                ],
                [
                  419413.027981108,
                  4576572.22443547
                ],
                [
                  419413.091347024,
                  4576572.27855425
                ],
                [
                  419413.155647793,
                  4576572.33155889
                ],
                [
                  419413.220863827,
                  4576572.38343326
                ],
                [
                  419413.28697526,
                  4576572.43416155
                ],
                [
                  419413.353961955,
                  4576572.48372831
                ],
                [
                  419413.421803508,
                  4576572.53211845
                ],
                [
                  419413.490479252,
                  4576572.57931721
                ],
                [
                  419413.559968268,
                  4576572.62531023
                ],
                [
                  419413.63024939,
                  4576572.67008349
                ],
                [
                  419413.701301209,
                  4576572.71362336
                ],
                [
                  419413.773102081,
                  4576572.75591658
                ],
                [
                  419413.845630137,
                  4576572.79695025
                ],
                [
                  419413.918863282,
                  4576572.83671188
                ],
                [
                  419413.992779211,
                  4576572.87518937
                ],
                [
                  419414.067355405,
                  4576572.91237098
                ],
                [
                  419414.142569151,
                  4576572.9482454
                ],
                [
                  419414.218397536,
                  4576572.98280169
                ],
                [
                  419414.294817462,
                  4576573.01602933
                ],
                [
                  419414.371805651,
                  4576573.04791819
                ],
                [
                  419414.449338653,
                  4576573.07845858
                ],
                [
                  419414.527392849,
                  4576573.10764117
                ],
                [
                  419414.605944463,
                  4576573.13545708
                ],
                [
                  419414.684969568,
                  4576573.16189785
                ],
                [
                  419414.764444092,
                  4576573.1869554
                ],
                [
                  419414.844343827,
                  4576573.21062212
                ],
                [
                  419414.924644434,
                  4576573.2328908
                ],
                [
                  419415.005321453,
                  4576573.25375464
                ],
                [
                  419415.407563007,
                  4576573.33585197
                ],
                [
                  419415.407563007,
                  4576573.33585197
                ],
                [
                  419415.407563007,
                  4576573.33585197
                ],
                [
                  419415.407563007,
                  4576573.33585197
                ],
                [
                  419415.407563007,
                  4576573.33585197
                ]
              ]
            },
            "properties": {
              "arc_id": "2030",
              "dma_id": 2
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419515.511351095,
                  4576480.64574749
                ],
                [
                  419459.897379372,
                  4576432.18288474
                ]
              ]
            },
            "properties": {
              "arc_id": "2002",
              "dma_id": 2
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419515.511351095,
                  4576480.64574749
                ],
                [
                  419500.15151319,
                  4576495.21133252
                ]
              ]
            },
            "properties": {
              "arc_id": "2001",
              "dma_id": 2
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419312.322662717,
                  4576620.46809454
                ],
                [
                  419314.681146872,
                  4576620.72476181
                ],
                [
                  419330.065768475,
                  4576622.03127163
                ]
              ]
            },
            "properties": {
              "arc_id": "140",
              "dma_id": 2
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419254.369012561,
                  4576614.16115991
                ],
                [
                  419312.322662717,
                  4576620.46809454
                ]
              ]
            },
            "properties": {
              "arc_id": "139",
              "dma_id": 2
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419347.181915642,
                  4576502.01763661
                ],
                [
                  419350.295440472,
                  4576504.72952149
                ],
                [
                  419373.06398809,
                  4576526.69401549
                ]
              ]
            },
            "properties": {
              "arc_id": "136",
              "dma_id": 2
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419285.906363436,
                  4576448.07380894
                ],
                [
                  419329.947470839,
                  4576487.00640885
                ],
                [
                  419347.181915642,
                  4576502.01763661
                ]
              ]
            },
            "properties": {
              "arc_id": "135",
              "dma_id": 2
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419337.286443227,
                  4576622.70708354
                ],
                [
                  419350.547814837,
                  4576567.14360362
                ],
                [
                  419373.06398809,
                  4576526.69401549
                ]
              ]
            },
            "properties": {
              "arc_id": "114467",
              "dma_id": 2
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419215.860811,
                  4576649.53989
                ],
                [
                  419226.243435,
                  4576719.84183
                ]
              ]
            },
            "properties": {
              "arc_id": "113936",
              "dma_id": 2
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419496.407004,
                  4576518.22625
                ],
                [
                  419497.97679729,
                  4576517.17624043
                ],
                [
                  419498.154674988,
                  4576517.02921581
                ],
                [
                  419498.361104584,
                  4576516.85290556
                ],
                [
                  419498.564425702,
                  4576516.67301948
                ],
                [
                  419498.764576408,
                  4576516.48961235
                ],
                [
                  419498.961495735,
                  4576516.30274005
                ],
                [
                  419499.155123699,
                  4576516.11245949
                ],
                [
                  419499.345401319,
                  4576515.91882863
                ],
                [
                  419499.532270635,
                  4576515.72190647
                ],
                [
                  419499.715674724,
                  4576515.52175298
                ],
                [
                  419499.89555772,
                  4576515.31842913
                ],
                [
                  419500.071864828,
                  4576515.11199685
                ],
                [
                  419500.244542345,
                  4576514.90251904
                ],
                [
                  419500.413537669,
                  4576514.69005949
                ],
                [
                  419500.578799325,
                  4576514.47468292
                ],
                [
                  419500.740276972,
                  4576514.25645495
                ],
                [
                  419500.897921421,
                  4576514.03544203
                ],
                [
                  419501.051684654,
                  4576513.81171151
                ],
                [
                  419501.201519831,
                  4576513.58533151
                ],
                [
                  419501.347381313,
                  4576513.35637102
                ],
                [
                  419501.489224668,
                  4576513.12489976
                ],
                [
                  419501.627006689,
                  4576512.89098825
                ],
                [
                  419501.760685406,
                  4576512.65470774
                ],
                [
                  419501.8902201,
                  4576512.4161302
                ],
                [
                  419502.015571314,
                  4576512.1753283
                ],
                [
                  419502.136700863,
                  4576511.9323754
                ],
                [
                  419502.253571851,
                  4576511.68734549
                ],
                [
                  419502.366148678,
                  4576511.44031323
                ],
                [
                  419502.474397052,
                  4576511.19135386
                ],
                [
                  419502.578283998,
                  4576510.94054321
                ],
                [
                  419502.677777873,
                  4576510.68795768
                ],
                [
                  419502.77284837,
                  4576510.43367421
                ],
                [
                  419502.863466528,
                  4576510.17777027
                ],
                [
                  419502.949604746,
                  4576509.92032379
                ],
                [
                  419503.031236784,
                  4576509.66141321
                ],
                [
                  419503.108337776,
                  4576509.40111738
                ],
                [
                  419503.180884237,
                  4576509.1395156
                ],
                [
                  419503.248854068,
                  4576508.87668756
                ],
                [
                  419503.312226566,
                  4576508.61271331
                ],
                [
                  419503.370982426,
                  4576508.34767326
                ],
                [
                  419503.42510375,
                  4576508.08164814
                ],
                [
                  419503.474574053,
                  4576507.81471899
                ],
                [
                  419503.519378266,
                  4576507.54696713
                ],
                [
                  419503.55950274,
                  4576507.2784741
                ],
                [
                  419503.594935254,
                  4576507.00932169
                ],
                [
                  419503.625665015,
                  4576506.7395919
                ],
                [
                  419503.651682661,
                  4576506.46936688
                ],
                [
                  419503.672980268,
                  4576506.19872895
                ],
                [
                  419503.689551348,
                  4576505.92776054
                ],
                [
                  419503.701390854,
                  4576505.6565442
                ],
                [
                  419503.708495178,
                  4576505.38516253
                ],
                [
                  419503.710862158,
                  4576505.11369821
                ],
                [
                  419503.708491071,
                  4576504.84223393
                ],
                [
                  419503.701382641,
                  4576504.57085237
                ],
                [
                  419503.689539032,
                  4576504.29963621
                ],
                [
                  419503.672963853,
                  4576504.02866805
                ],
                [
                  419503.651662151,
                  4576503.75803044
                ],
                [
                  419503.625640417,
                  4576503.48780582
                ],
                [
                  419503.594906575,
                  4576503.21807649
                ],
                [
                  419503.559469989,
                  4576502.94892463
                ],
                [
                  419503.519341453,
                  4576502.68043221
                ],
                [
                  419503.47453319,
                  4576502.41268103
                ],
                [
                  419503.425058848,
                  4576502.14575263
                ],
                [
                  419503.370933499,
                  4576501.87972834
                ],
                [
                  419503.31217363,
                  4576501.61468918
                ],
                [
                  419503.248797139,
                  4576501.35071589
                ],
                [
                  419503.180823331,
                  4576501.08788888
                ],
                [
                  419503.108272912,
                  4576500.8262882
                ],
                [
                  419503.031167982,
                  4576500.56599355
                ],
                [
                  419502.949532027,
                  4576500.30708421
                ],
                [
                  419502.863389915,
                  4576500.04963904
                ],
                [
                  419502.772767885,
                  4576499.79373647
                ],
                [
                  419502.677693541,
                  4576499.53945445
                ],
                [
                  419502.578195845,
                  4576499.28687044
                ],
                [
                  419502.474305104,
                  4576499.03606137
                ],
                [
                  419502.366052964,
                  4576498.78710364
                ],
                [
                  419502.253472399,
                  4576498.54007308
                ],
                [
                  419502.136597704,
                  4576498.29504496
                ],
                [
                  419502.015464479,
                  4576498.0520939
                ],
                [
                  419501.890109623,
                  4576497.81129391
                ],
                [
                  419501.760571319,
                  4576497.57271834
                ],
                [
                  419501.626889027,
                  4576497.33643985
                ],
                [
                  419501.489103467,
                  4576497.10253044
                ],
                [
                  419501.347256611,
                  4576496.87106134
                ],
                [
                  419501.201391665,
                  4576496.64210306
                ],
                [
                  419501.051553063,
                  4576496.41572534
                ],
                [
                  419500.897786446,
                  4576496.19199715
                ],
                [
                  419500.740138652,
                  4576495.97098664
                ],
                [
                  419500.578657704,
                  4576495.75276112
                ],
                [
                  419500.41339279,
                  4576495.53738706
                ],
                [
                  419500.15151319,
                  4576495.21133252
                ]
              ]
            },
            "properties": {
              "arc_id": "113922",
              "dma_id": 2
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419415.407563007,
                  4576573.33585197
                ],
                [
                  419415.439932934,
                  4576573.33936154
                ],
                [
                  419415.525759995,
                  4576573.34762509
                ],
                [
                  419415.611718202,
                  4576573.35438949
                ],
                [
                  419415.697781373,
                  4576573.35965268
                ],
                [
                  419415.783923291,
                  4576573.36341306
                ],
                [
                  419415.870117717,
                  4576573.36566949
                ],
                [
                  419415.956338396,
                  4576573.36642127
                ],
                [
                  419416.042559063,
                  4576573.36566818
                ],
                [
                  419416.128753455,
                  4576573.36341044
                ],
                [
                  419416.214895316,
                  4576573.35964875
                ],
                [
                  419416.300958407,
                  4576573.35438425
                ],
                [
                  419416.386916512,
                  4576573.34761854
                ],
                [
                  419416.472743447,
                  4576573.33935369
                ],
                [
                  419416.55841307,
                  4576573.32959221
                ],
                [
                  419416.643899282,
                  4576573.31833707
                ],
                [
                  419416.729176046,
                  4576573.30559171
                ],
                [
                  419416.814217385,
                  4576573.29136001
                ],
                [
                  419416.898997394,
                  4576573.2756463
                ],
                [
                  419416.983490248,
                  4576573.25845536
                ],
                [
                  419417.067670211,
                  4576573.23979244
                ],
                [
                  419417.15151164,
                  4576573.21966323
                ],
                [
                  419417.234988996,
                  4576573.19807383
                ],
                [
                  419417.318076851,
                  4576573.17503085
                ],
                [
                  419417.400749896,
                  4576573.1505413
                ],
                [
                  419417.482982949,
                  4576573.12461263
                ],
                [
                  419417.564750959,
                  4576573.09725274
                ],
                [
                  419417.646029019,
                  4576573.06846998
                ],
                [
                  419417.726792372,
                  4576573.0382731
                ],
                [
                  419417.807016417,
                  4576573.0066713
                ],
                [
                  419417.886676715,
                  4576572.97367421
                ],
                [
                  419417.965749002,
                  4576572.93929189
                ],
                [
                  419418.044209192,
                  4576572.9035348
                ],
                [
                  419418.122033385,
                  4576572.86641384
                ],
                [
                  419418.199197875,
                  4576572.82794031
                ],
                [
                  419418.275679157,
                  4576572.78812594
                ],
                [
                  419418.351453934,
                  4576572.74698285
                ],
                [
                  419418.426499124,
                  4576572.70452357
                ],
                [
                  419418.500791867,
                  4576572.66076104
                ],
                [
                  419418.574309534,
                  4576572.61570858
                ],
                [
                  419418.647029731,
                  4576572.56937993
                ],
                [
                  419418.718930305,
                  4576572.5217892
                ],
                [
                  419418.789989356,
                  4576572.47295087
                ],
                [
                  419418.860185238,
                  4576572.42287983
                ],
                [
                  419418.929496568,
                  4576572.37159133
                ],
                [
                  419418.997902234,
                  4576572.31910099
                ],
                [
                  419419.0653814,
                  4576572.2654248
                ],
                [
                  419419.131913509,
                  4576572.21057911
                ],
                [
                  419419.156234165,
                  4576572.19003745
                ],
                [
                  419423.082723721,
                  4576568.79335001
                ],
                [
                  419425.407428711,
                  4576566.87698144
                ],
                [
                  419427.765224878,
                  4576565.00147645
                ],
                [
                  419430.155394015,
                  4576563.16740631
                ],
                [
                  419432.577208053,
                  4576561.37532972
                ],
                [
                  419435.029929283,
                  4576559.62579256
                ],
                [
                  419434.558821551,
                  4576559.9568434
                ],
                [
                  419458.441324682,
                  4576543.62093486
                ],
                [
                  419496.407004,
                  4576518.22625
                ]
              ]
            },
            "properties": {
              "arc_id": "113921",
              "dma_id": 2
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419229.454918825,
                  4576913.22055591
                ],
                [
                  419245.971118,
                  4576895.372
                ]
              ]
            },
            "properties": {
              "arc_id": "2205",
              "dma_id": 4
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419260.432306721,
                  4576879.74423155
                ],
                [
                  419261.386324944,
                  4576878.71325297
                ]
              ]
            },
            "properties": {
              "arc_id": "113905",
              "dma_id": 4
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419245.971118,
                  4576895.372
                ],
                [
                  419260.432306721,
                  4576879.74423155
                ]
              ]
            },
            "properties": {
              "arc_id": "113884",
              "dma_id": 4
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419234.266236955,
                  4576871.14014719
                ],
                [
                  419244.400038379,
                  4576873.96743835
                ]
              ]
            },
            "properties": {
              "arc_id": "2207",
              "dma_id": 4
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419259.375662416,
                  4576878.15149207
                ],
                [
                  419261.386324944,
                  4576878.71325297
                ]
              ]
            },
            "properties": {
              "arc_id": "113907",
              "dma_id": 4
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419244.400038379,
                  4576873.96743835
                ],
                [
                  419259.375662416,
                  4576878.15149207
                ]
              ]
            },
            "properties": {
              "arc_id": "113881",
              "dma_id": 4
            }
          }
        ]
      }
    }
  }
}
```