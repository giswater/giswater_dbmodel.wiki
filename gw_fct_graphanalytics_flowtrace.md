***
## Description
Function to analyze flow trace of network from one node. Arcs connected and arcs disconnected must be checked by using this function

## Input example
```TSQL
SELECT gw_fct_graphanalytics_flowtrace($${
"client":{"device":4, "infoType":1, "lang":"ES"}, 
"form":{}, "feature":{}, 
"data":{"filterFields":{}, "pageInfo":{}, "parameters":{"graphClass":"CONNECTEDARCS", "nodeId":"89"}}}$$);
```

**Common input parameters:**[ (`client`, `form`, `feature`)](https://github.com/Giswater/giswater_dbmodel/wiki/PLpgSQL-function-input-parameters)

**Specific input parameters:** (`data`)<br/> 
We always work with names as much autodocumented as possible. If you feel some else please request it to info@giswater.org.

**Common output parameters:**[ (`status`, `message`, `version`)](https://github.com/Giswater/giswater_dbmodel/wiki/PLpgSQL-function-output-parameters)

**Specific output parameters:** (`body`)<br/> 
We always work with names as much autodocumented as possible. If you feel some else please request it to info@giswater.org.

## Output example
```yaml
{
  "status": "Accepted",
  "message": {
    "level": 1,
    "text": "Mapzones dynamic analysis done succesfully"
  },
  "version": "3.5.002",
  "body": {
    "form": {},
    "data": {
      "info": {
        "geometryType": "",
        "values": [
          {
            "id": 3552,
            "message": "FLOWTRACE ANALYTICS - CONNECTEDARCS"
          },
          {
            "id": 3553,
            "message": "----------------------------------------------------------"
          },
          {
            "id": 3556,
            "message": ""
          },
          {
            "id": 3554,
            "message": "INFO"
          },
          {
            "id": 3555,
            "message": "-------"
          },
          {
            "id": 3557,
            "message": "Number of arcs identifed on the process: 119"
          }
        ]
      },
      "line": {
        "geometryType": "LineString",
        "features": [
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419124.91,
                  4576639.1
                ],
                [
                  419163.738,
                  4576631.41
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "160",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC080"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419176.168,
                  4576489.77
                ],
                [
                  419303.932,
                  4576470.67
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "204",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC060"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419270.082,
                  4576441.02
                ],
                [
                  419244.856879588,
                  4576447.2188753
                ],
                [
                  419267.993290697,
                  4576466.33156274
                ],
                [
                  419270.082,
                  4576441.02
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "332",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419619.964929625,
                  4576466.49425227
                ],
                [
                  419621.071645297,
                  4576464.18244635
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "342",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "VIRTUAL"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419597.71911167,
                  4576460.64008965
                ],
                [
                  419598.612344125,
                  4576460.09364868
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "300",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "VIRTUAL"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419596.80173189,
                  4576461.22464037
                ],
                [
                  419597.71911167,
                  4576460.64008965
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "20589",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "VIRTUAL"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419619.964929625,
                  4576466.49425227
                ],
                [
                  419618.156905267,
                  4576467.08684429
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "303",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "VIRTUAL"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419597.71911167,
                  4576460.64008965
                ],
                [
                  419599.14397215,
                  4576461.022287
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "20591",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "VIRTUAL"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419617.364628432,
                  4576465.81173833
                ],
                [
                  419619.964929625,
                  4576466.49425227
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "20594",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "VIRTUAL"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419618.156905267,
                  4576467.08684429
                ],
                [
                  419595.90798011,
                  4576474.37907755
                ],
                [
                  419551.269990135,
                  4576503.64989065
                ],
                [
                  419506.485646094,
                  4576533.50612001
                ],
                [
                  419456.578909762,
                  4576566.43578475
                ],
                [
                  419442.382565409,
                  4576576.3878612
                ],
                [
                  419400.671656744,
                  4576612.83002351
                ],
                [
                  419364.083140371,
                  4576645.17427198
                ],
                [
                  419306.126930436,
                  4576695.95913271
                ],
                [
                  419292.955064542,
                  4576707.08204168
                ],
                [
                  419260.757170134,
                  4576729.32785964
                ],
                [
                  419177.774415,
                  4576785.08875859
                ],
                [
                  419225.833431256,
                  4576823.59817206
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "245",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "PP020"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419521.822,
                  4576507.36
                ],
                [
                  419556.27,
                  4576487.02
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "335",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "RC200"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419160.745454072,
                  4576237.72665109
                ],
                [
                  419197.20920893,
                  4576248.28956421
                ]
              ]
            },
            "properties": {
              "state": 2,
              "arc_id": "20605",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC080"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419082.631,
                  4576322.77
                ],
                [
                  419108.509678264,
                  4576292.27758594
                ]
              ]
            },
            "properties": {
              "state": 2,
              "arc_id": "20602",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC080"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419332.052,
                  4576340.93
                ],
                [
                  419361.998,
                  4576367.45
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "183",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC080"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419301.942,
                  4576314.6
                ],
                [
                  419332.052,
                  4576340.93
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "182",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC080"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419197.20920893,
                  4576248.28956421
                ],
                [
                  419238.764,
                  4576266.18
                ]
              ]
            },
            "properties": {
              "state": 2,
              "arc_id": "20606",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC080"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419272.324,
                  4576287.71
                ],
                [
                  419301.942,
                  4576314.6
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "181",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC080"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419238.764,
                  4576266.18
                ],
                [
                  419272.324,
                  4576287.71
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "180",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC080"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419201.587,
                  4576623.79
                ],
                [
                  419210.224138113,
                  4576623.07625209
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "18776",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC080"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419210.224138113,
                  4576623.07625209
                ],
                [
                  419236.241,
                  4576621.19
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "18777",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC080"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419328.255787356,
                  4576661.64618214
                ],
                [
                  419359.335255905,
                  4576634.05449876
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "143",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC080"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419213.297,
                  4576568.16
                ],
                [
                  419214.605877284,
                  4576600.82468796
                ],
                [
                  419215.535943875,
                  4576604.07982782
                ],
                [
                  419216.582256917,
                  4576606.17241433
                ],
                [
                  419218.44235668,
                  4576608.26499466
                ],
                [
                  419236.241,
                  4576621.19
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "207",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC080"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419211.489,
                  4576528.2
                ],
                [
                  419213.297,
                  4576568.16
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "206",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC080"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419361.998,
                  4576367.45
                ],
                [
                  419391.934,
                  4576393.98
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "184",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC080"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419391.934,
                  4576393.98
                ],
                [
                  419422.3,
                  4576420.01
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "185",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC080"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419052.982,
                  4576653.05
                ],
                [
                  419087.284,
                  4576646.16
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "158",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC080"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419261.882072405,
                  4576716.30486979
                ],
                [
                  419294.850540662,
                  4576691.52640459
                ],
                [
                  419305.703550882,
                  4576682.75328445
                ],
                [
                  419316.709200397,
                  4576672.66920429
                ],
                [
                  419328.255787356,
                  4576661.64618214
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "337",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC080"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  418847.486,
                  4576654.33
                ],
                [
                  418848.668,
                  4576694.31
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "169",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC060"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  418846.304,
                  4576614.35
                ],
                [
                  418847.486,
                  4576654.33
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "168",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC060"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  418849.568,
                  4576734.25
                ],
                [
                  418848.668,
                  4576694.31
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "152",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC060"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  418850.668,
                  4576774.21
                ],
                [
                  418849.568,
                  4576734.25
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "151",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC060"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419008.546,
                  4576784.07
                ],
                [
                  419041.4,
                  4576776.27
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "227",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC060"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419041.4,
                  4576776.27
                ],
                [
                  419033.689,
                  4576737.02
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "228",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC060"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  418892.975,
                  4576686.44
                ],
                [
                  418937.045,
                  4576677.15
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "154",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC060"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  418848.668,
                  4576694.31
                ],
                [
                  418892.975,
                  4576686.44
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "153",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC060"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419142.149,
                  4576491.32
                ],
                [
                  419176.168,
                  4576489.77
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "203",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC060"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419087.284,
                  4576646.16
                ],
                [
                  419124.91,
                  4576639.1
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "159",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC080"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419063.514,
                  4576505.57
                ],
                [
                  419102.594,
                  4576497.27
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "201",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC060"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419102.594,
                  4576497.27
                ],
                [
                  419142.149,
                  4576491.32
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "202",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC060"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419390.28,
                  4576553.64
                ],
                [
                  419417.581,
                  4576582.88
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "197",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC060"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419195.301,
                  4576760.64
                ],
                [
                  419228.594,
                  4576738.47
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "141",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC060"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419364.069,
                  4576523.42
                ],
                [
                  419390.28,
                  4576553.64
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "196",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC060"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419334.127,
                  4576496.9
                ],
                [
                  419364.069,
                  4576523.42
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "195",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC060"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419018.77422272,
                  4576660.45015744
                ],
                [
                  419052.982,
                  4576653.05
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "157",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC060"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419162.008,
                  4576782.81
                ],
                [
                  419195.301,
                  4576760.64
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "140",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC060"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  418969.41,
                  4576792.33
                ],
                [
                  419008.546,
                  4576784.07
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "226",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC060"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  418930.273,
                  4576800.6
                ],
                [
                  418969.41,
                  4576792.33
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "225",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC060"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  418981.535,
                  4576667.92
                ],
                [
                  419018.77422272,
                  4576660.45015744
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "156",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC060"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  418937.045,
                  4576677.15
                ],
                [
                  418981.535,
                  4576667.92
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "155",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC060"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419033.689,
                  4576737.02
                ],
                [
                  419025.977,
                  4576697.77
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "229",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC060"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419025.977,
                  4576697.77
                ],
                [
                  419018.77422272,
                  4576660.45015744
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "20608",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC060"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419057.823,
                  4576354.15
                ],
                [
                  419082.631,
                  4576322.77
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "176",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC060"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  418992.757,
                  4576541.77
                ],
                [
                  419035.984403084,
                  4576514.25423816
                ],
                [
                  419063.514,
                  4576505.57
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "338",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC060"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419228.594,
                  4576738.47
                ],
                [
                  419261.882072405,
                  4576716.30486979
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "142",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC060"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  418973.607,
                  4576628.72
                ],
                [
                  418981.535,
                  4576667.92
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "213",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419081.547,
                  4576386.35
                ],
                [
                  419057.823,
                  4576354.15
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "218",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419108.816,
                  4576560.74
                ],
                [
                  419117.186,
                  4576599.85
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "210",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419117.186,
                  4576599.85
                ],
                [
                  419124.91,
                  4576639.1
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "211",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  418950.828,
                  4576569.03
                ],
                [
                  418992.757,
                  4576541.77
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "200",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  418966.101,
                  4576499.47
                ],
                [
                  418992.757,
                  4576541.77
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "215",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  418852.455,
                  4576489.3
                ],
                [
                  418885.884,
                  4576467.34
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "170",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  418867.716,
                  4576624.62
                ],
                [
                  418909.266,
                  4576596.81
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "198",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  418909.266,
                  4576596.81
                ],
                [
                  418950.828,
                  4576569.03
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "199",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419020.041,
                  4576377.49
                ],
                [
                  419057.823,
                  4576354.15
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "175",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  418919.314,
                  4576445.37
                ],
                [
                  418953.664,
                  4576422.09
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "172",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  418986.896,
                  4576399.86
                ],
                [
                  419020.041,
                  4576377.49
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "174",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  418953.664,
                  4576422.09
                ],
                [
                  418986.896,
                  4576399.86
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "173",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  418851.428,
                  4576814.16
                ],
                [
                  418850.668,
                  4576774.21
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "150",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419062.128,
                  4576849.32
                ],
                [
                  419095.421,
                  4576827.15
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "137",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419095.421,
                  4576827.15
                ],
                [
                  419128.714,
                  4576804.98
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "138",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  418890.852,
                  4576807.38
                ],
                [
                  418930.273,
                  4576800.6
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "224",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  418979.174,
                  4576876.02
                ],
                [
                  418954.445,
                  4576838.5
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "222",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  418852.419,
                  4576854.09
                ],
                [
                  418851.428,
                  4576814.16
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "149",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  418865.249,
                  4576924.34
                ],
                [
                  418857.322640627,
                  4576912.4206775
                ],
                [
                  418852.419,
                  4576854.09
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "336",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419028.835,
                  4576871.49
                ],
                [
                  419062.128,
                  4576849.32
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "136",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419100.726,
                  4576521.49
                ],
                [
                  419108.816,
                  4576560.74
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "209",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  418885.884,
                  4576467.34
                ],
                [
                  418919.314,
                  4576445.37
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "171",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  418845.122,
                  4576574.36
                ],
                [
                  418846.304,
                  4576614.35
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "167",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  418843.94,
                  4576534.38
                ],
                [
                  418845.122,
                  4576574.36
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "166",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419206.105,
                  4576410.23
                ],
                [
                  419204.194,
                  4576370.27
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "189",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419202.649,
                  4576330.3
                ],
                [
                  419200.277,
                  4576280.36
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "191",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419200.277,
                  4576280.36
                ],
                [
                  419238.764,
                  4576266.18
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "192",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419228.868,
                  4576703.86
                ],
                [
                  419220.633,
                  4576654.54
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "220",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419220.633,
                  4576654.54
                ],
                [
                  419236.241,
                  4576621.19
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "221",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419207.757,
                  4576448.3
                ],
                [
                  419210.133,
                  4576488.23
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "219",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419109.623,
                  4576427.68
                ],
                [
                  419081.547,
                  4576386.35
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "217",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419303.932,
                  4576470.67
                ],
                [
                  419334.127,
                  4576496.9
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "194",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419270.082,
                  4576441.02
                ],
                [
                  419303.932,
                  4576470.67
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "193",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419128.714,
                  4576804.98
                ],
                [
                  419162.008,
                  4576782.81
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "139",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419068.4,
                  4576818.34
                ],
                [
                  419041.4,
                  4576776.27
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "331",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  418962.249,
                  4576915.84
                ],
                [
                  418995.542,
                  4576893.67
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "134",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  418995.542,
                  4576893.67
                ],
                [
                  419028.835,
                  4576871.49
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "135",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  418963.662,
                  4576579.72
                ],
                [
                  418973.607,
                  4576628.72
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "212",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  418928.955,
                  4576938.01
                ],
                [
                  418962.249,
                  4576915.84
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "133",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "WACCEL-CC020"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419210.133,
                  4576488.23
                ],
                [
                  419211.489,
                  4576528.2
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "205",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC080"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419621.071645297,
                  4576464.18244635
                ],
                [
                  419633.136795519,
                  4576438.97968796
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "244",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC060"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  418954.445,
                  4576838.5
                ],
                [
                  418930.273,
                  4576800.6
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "323",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  418938.516,
                  4576457.77
                ],
                [
                  418966.101,
                  4576499.47
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "214",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419204.194,
                  4576370.27
                ],
                [
                  419202.649,
                  4576330.3
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "190",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419225.833431256,
                  4576823.59817206
                ],
                [
                  419269.739650903,
                  4576858.57679372
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "340",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419125.737,
                  4576469.65
                ],
                [
                  419109.623,
                  4576427.68
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "216",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419599.14397215,
                  4576461.022287
                ],
                [
                  419617.364628432,
                  4576465.81173833
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "20595",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC040"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419278.147054462,
                  4576625.69916408
                ],
                [
                  419320.96575467,
                  4576629.1175467
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "164",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "SIPHON-CC100"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419236.241,
                  4576621.19
                ],
                [
                  419278.147054462,
                  4576625.69916408
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "163",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC100"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419486.162,
                  4576476.11
                ],
                [
                  419521.822,
                  4576507.36
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "188",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC100"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419422.3,
                  4576420.01
                ],
                [
                  419452.219,
                  4576446.56
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "186",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC100"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419452.219,
                  4576446.56
                ],
                [
                  419486.162,
                  4576476.11
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "187",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC100"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419633.136795519,
                  4576438.97968796
                ],
                [
                  419639.831361578,
                  4576432.31149279
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "246",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "RC200"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419598.612344125,
                  4576460.09364868
                ],
                [
                  419633.136795519,
                  4576438.97968796
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "242",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "RC200"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419556.27,
                  4576487.02
                ],
                [
                  419596.80173189,
                  4576461.22464037
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "20588",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "RC200"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419487.672,
                  4576533.1
                ],
                [
                  419521.822,
                  4576507.36
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "148",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "RC150"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419320.96575467,
                  4576629.1175467
                ],
                [
                  419359.335255905,
                  4576634.05449876
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "165",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "RC150"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419451.968,
                  4576557.06
                ],
                [
                  419487.672,
                  4576533.1
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "147",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "RC150"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419417.581,
                  4576582.88
                ],
                [
                  419451.968,
                  4576557.06
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "146",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "RC150"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419383.795324003,
                  4576612.91005655
                ],
                [
                  419417.581,
                  4576582.88
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "145",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "EG150"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419359.335255905,
                  4576634.05449876
                ],
                [
                  419365.511309852,
                  4576628.45628701
                ],
                [
                  419383.795324003,
                  4576612.91005655
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "144",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "EG150"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419163.738,
                  4576631.41
                ],
                [
                  419201.587,
                  4576623.79
                ]
              ]
            },
            "properties": {
              "state": 1,
              "arc_id": "161",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC080"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419108.509678264,
                  4576292.27758594
                ],
                [
                  419132.963545609,
                  4576260.87824148
                ]
              ]
            },
            "properties": {
              "state": 2,
              "arc_id": "20603",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC080"
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "LineString",
              "coordinates": [
                [
                  419132.963545609,
                  4576260.87824148
                ],
                [
                  419160.745454072,
                  4576237.72665109
                ]
              ]
            },
            "properties": {
              "state": 2,
              "arc_id": "20604",
              "expl_id": 1,
              "descript": null,
              "arccat_id": "CC080"
            }
          }
        ]
      }
    },
    "returnManager": {
      "style": {
        "point": {
          "style": "unique",
          "values": {
            "width": 3,
            "color": [
              255,
              1,
              1
            ],
            "transparency": 0.5
          }
        },
        "line": {
          "style": "unique",
          "values": {
            "width": 3,
            "color": [
              255,
              1,
              1
            ],
            "transparency": 0.5
          }
        },
        "polygon": {
          "style": "unique",
          "values": {
            "width": 3,
            "color": [
              255,
              1,
              1
            ],
            "transparency": 0.5
          }
        }
      },
      "functionId": 2772
    }
  }
}
```