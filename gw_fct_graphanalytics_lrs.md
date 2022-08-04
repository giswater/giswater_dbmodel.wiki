***
## Description
Graphanalytics using LRS

## Input example
```TSQL
SELECT gw_fct_graphanalytics_lrs($${"client":{"device":4, "infoType":1, "lang":"ES"}, 
"form":{}, "feature":{}, 
"data":{"parameters":{"exploitation":"1"}}}$$);

```

## Output example
```yaml
{
  "status": "Accepted",
  "message": {
    "priority": 1,
    "text": "LRS process done successfully"
  },
  "version": "3.0.100",
  "body": {
    "form": {},
    "data": {
      "info": {
        "geometryType": "",
        "values": [
          {
            "id": 83328,
            "message": "INFO: State have been forced to '1'"
          },
          {
            "id": 83329,
            "message": "INFO: All psectors have been disabled to execute this analysis"
          },
          {
            "id": 83330,
            "message": "INFO: Bifurcation on node 103102. One arc is the continuation of a previous branch."
          },
          {
            "id": 83331,
            "message": "INFO: Bifurcation on node 103105. One arc is the continuation of a previous branch."
          },
          {
            "id": 83332,
            "message": "INFO: Bifurcation on node 103108. One arc is the continuation of a previous branch."
          },
          {
            "id": 83333,
            "message": "INFO: Bifurcation on node 103111. One arc is the continuation of a previous branch."
          },
          {
            "id": 83334,
            "message": "INFO: Bifurcation on node 103114. One arc is the continuation of a previous branch."
          },
          {
            "id": 83335,
            "message": "INFO: Bifurcation on node 103117. One arc is the continuation of a previous branch."
          },
          {
            "id": 83336,
            "message": "INFO: Bifurcation on node 32885. One arc is the continuation of a previous branch."
          },
          {
            "id": 83337,
            "message": "INFO: Bifurcation on node 103163. One arc is the continuation of a previous branch."
          },
          {
            "id": 83338,
            "message": "INFO: Bifurcation on node 103160. One arc is the continuation of a previous branch."
          },
          {
            "id": 83339,
            "message": "INFO: Bifurcation on node 5993. One arc is the continuation of a previous branch."
          },
          {
            "id": 83340,
            "message": "INFO: Bifurcation on node 103099. One arc is the continuation of a previous branch."
          },
          {
            "id": 83341,
            "message": "INFO: Bifurcation on node 103090. One arc is the continuation of a previous branch."
          },
          {
            "id": 83342,
            "message": "INFO: Bifurcation on node 103087. One arc is the continuation of a previous branch."
          },
          {
            "id": 83343,
            "message": "INFO: Bifurcation on node 32869. One arc is the continuation of a previous branch."
          },
          {
            "id": 83344,
            "message": "INFO: Bifurcation on node 5995. One arc is the continuation of a previous branch."
          },
          {
            "id": 83345,
            "message": "INFO: Bifurcation on node 102567. One arc is the continuation of a previous branch."
          },
          {
            "id": 83346,
            "message": "INFO: Bifurcation on node 103127. One arc is the continuation of a previous branch."
          },
          {
            "id": 83347,
            "message": "INFO: Bifurcation on node 103096. One arc is the continuation of a previous branch."
          },
          {
            "id": 83348,
            "message": "INFO: Bifurcation on node 103093. One arc is the continuation of a previous branch."
          },
          {
            "id": 83349,
            "message": "INFO: Bifurcation on node 1983. One arc is the continuation of a previous branch."
          },
          {
            "id": 83350,
            "message": "INFO: Bifurcation on node 32705. One arc is the continuation of a previous branch."
          },
          {
            "id": 83351,
            "message": "INFO: Bifurcation on node 1984. One arc is the continuation of a previous branch."
          },
          {
            "id": 83352,
            "message": "INFO: Bifurcation on node 2151. One arc is the continuation of a previous branch."
          },
          {
            "id": 83353,
            "message": "INFO: Bifurcation on node 10286. One arc is the continuation of a previous branch."
          },
          {
            "id": 83354,
            "message": "INFO: Bifurcation on node 28282. One arc is the continuation of a previous branch."
          },
          {
            "id": 83355,
            "message": "INFO: Bifurcation on node 28544. One arc is the continuation of a previous branch."
          },
          {
            "id": 83356,
            "message": "INFO: Bifurcation on node 28283. One arc is the continuation of a previous branch."
          },
          {
            "id": 83357,
            "message": "INFO: Bifurcation on node 28543. One arc is the continuation of a previous branch."
          },
          {
            "id": 83358,
            "message": "INFO: Bifurcation on node 13936. One arc is the continuation of a previous branch."
          },
          {
            "id": 83359,
            "message": "INFO: Bifurcation on node 13940. One arc is the continuation of a previous branch."
          },
          {
            "id": 83360,
            "message": "INFO: Bifurcation on node 10261. One arc is the continuation of a previous branch."
          },
          {
            "id": 83361,
            "message": "INFO: Bifurcation on node 13941. One arc is the continuation of a previous branch."
          },
          {
            "id": 83362,
            "message": "INFO: Bifurcation on node 13945. One arc is the continuation of a previous branch."
          },
          {
            "id": 83363,
            "message": "INFO: Bifurcation on node 13946. One arc is the continuation of a previous branch."
          },
          {
            "id": 83364,
            "message": "INFO: Bifurcation on node 13948. One arc is the continuation of a previous branch."
          },
          {
            "id": 83365,
            "message": "INFO: Bifurcation on node 10325. One arc is the continuation of a previous branch."
          },
          {
            "id": 83366,
            "message": "INFO: Bifurcation on node 13449. One arc is the continuation of a previous branch."
          },
          {
            "id": 83367,
            "message": "INFO: Bifurcation on node 6134. One arc is the continuation of a previous branch."
          },
          {
            "id": 83368,
            "message": "INFO: Bifurcation on node 32931. One arc is the continuation of a previous branch."
          },
          {
            "id": 83369,
            "message": "INFO: Bifurcation on node 102570. One arc is the continuation of a previous branch."
          },
          {
            "id": 83370,
            "message": "INFO: Bifurcation on node 32870. One arc is the continuation of a previous branch."
          },
          {
            "id": 83371,
            "message": "INFO: Bifurcation on node 6136. One arc is the continuation of a previous branch."
          },
          {
            "id": 83372,
            "message": "INFO: Bifurcation on node 102573. One arc is the continuation of a previous branch."
          },
          {
            "id": 83373,
            "message": "INFO: Bifurcation on node 32822. One arc is the continuation of a previous branch."
          },
          {
            "id": 83374,
            "message": "INFO: Bifurcation on node 32821. One arc is the continuation of a previous branch."
          },
          {
            "id": 83375,
            "message": "INFO: Bifurcation on node 32850. One arc is the continuation of a previous branch."
          },
          {
            "id": 83376,
            "message": "INFO: Bifurcation on node 103203. One arc is the continuation of a previous branch."
          },
          {
            "id": 83377,
            "message": "INFO: Bifurcation on node 2171. One arc is the continuation of a previous branch."
          },
          {
            "id": 83378,
            "message": "INFO: Bifurcation on node 32838. One arc is the continuation of a previous branch."
          },
          {
            "id": 83379,
            "message": "INFO: Bifurcation on node 32839. One arc is the continuation of a previous branch."
          },
          {
            "id": 83380,
            "message": "INFO: Bifurcation on node 33604. One arc is the continuation of a previous branch."
          },
          {
            "id": 83381,
            "message": "INFO: Bifurcation on node 32962. One arc is the continuation of a previous branch."
          },
          {
            "id": 83382,
            "message": "INFO: Bifurcation on node 7686. One arc is the continuation of a previous branch."
          },
          {
            "id": 83383,
            "message": "INFO: Bifurcation on node 13145. One arc is the continuation of a previous branch."
          },
          {
            "id": 83384,
            "message": "INFO: Bifurcation on node 32092. One arc is the continuation of a previous branch."
          },
          {
            "id": 83385,
            "message": "INFO: Bifurcation on node 7683. One arc is the continuation of a previous branch."
          },
          {
            "id": 83386,
            "message": "INFO: Bifurcation on node 32841. One arc is the continuation of a previous branch."
          },
          {
            "id": 83387,
            "message": "INFO: Bifurcation on node 32550. One arc is the continuation of a previous branch."
          },
          {
            "id": 83388,
            "message": "INFO: Bifurcation on node 32554. One arc is the continuation of a previous branch."
          },
          {
            "id": 83389,
            "message": "INFO: Bifurcation on node 32555. One arc is the continuation of a previous branch."
          },
          {
            "id": 83390,
            "message": "INFO: Bifurcation on node 102812. One arc is the continuation of a previous branch."
          },
          {
            "id": 83391,
            "message": "INFO: Bifurcation on node 27318. One arc is the continuation of a previous branch."
          },
          {
            "id": 83392,
            "message": "INFO: Bifurcation on node 103173. One arc is the continuation of a previous branch."
          },
          {
            "id": 83393,
            "message": "INFO: Bifurcation on node 33011. One arc is the continuation of a previous branch."
          },
          {
            "id": 83394,
            "message": "INFO: Bifurcation on node 3278. One arc is the continuation of a previous branch."
          },
          {
            "id": 83395,
            "message": "INFO: Bifurcation on node 33015. One arc is the continuation of a previous branch."
          },
          {
            "id": 83396,
            "message": "INFO: Bifurcation on node 3279. One arc is the continuation of a previous branch."
          },
          {
            "id": 83397,
            "message": "INFO: Bifurcation on node 3280. One arc is the continuation of a previous branch."
          },
          {
            "id": 83398,
            "message": "INFO: Bifurcation on node 3300. One arc is the continuation of a previous branch."
          },
          {
            "id": 83399,
            "message": "INFO: Bifurcation on node 33016. One arc is the continuation of a previous branch."
          },
          {
            "id": 83400,
            "message": "INFO: Bifurcation on node 33018. One arc is the continuation of a previous branch."
          },
          {
            "id": 83401,
            "message": "INFO: Bifurcation on node 33017. One arc is the continuation of a previous branch."
          },
          {
            "id": 83402,
            "message": "INFO: Bifurcation on node 14435. One arc is the continuation of a previous branch."
          },
          {
            "id": 83403,
            "message": "INFO: Bifurcation on node 102776. One arc is the continuation of a previous branch."
          },
          {
            "id": 83404,
            "message": "INFO: Bifurcation on node 3182. One arc is the continuation of a previous branch."
          },
          {
            "id": 83405,
            "message": "INFO: Bifurcation on node 3309. One arc is the continuation of a previous branch."
          },
          {
            "id": 83406,
            "message": "INFO: Bifurcation on node 33038. One arc is the continuation of a previous branch."
          },
          {
            "id": 83407,
            "message": "INFO: Bifurcation on node 3183. One arc is the continuation of a previous branch."
          },
          {
            "id": 83408,
            "message": "INFO: Bifurcation on node 102618. One arc is the continuation of a previous branch."
          },
          {
            "id": 83409,
            "message": "INFO: Bifurcation on node 33032. One arc is the continuation of a previous branch."
          },
          {
            "id": 83410,
            "message": "INFO: Bifurcation on node 3339. One arc is the continuation of a previous branch."
          },
          {
            "id": 83411,
            "message": "INFO: Bifurcation on node 32928. One arc is the continuation of a previous branch."
          },
          {
            "id": 83412,
            "message": "INFO: Bifurcation on node 9827. One arc is the continuation of a previous branch."
          },
          {
            "id": 83413,
            "message": "INFO: Bifurcation on node 27522. One arc is the continuation of a previous branch."
          },
          {
            "id": 83414,
            "message": "INFO: Bifurcation on node 33073. One arc is the continuation of a previous branch."
          },
          {
            "id": 83415,
            "message": "INFO: Bifurcation on node 32811. One arc is the continuation of a previous branch."
          },
          {
            "id": 83416,
            "message": "INFO: Bifurcation on node 10406. One arc is the continuation of a previous branch."
          },
          {
            "id": 83417,
            "message": "INFO: Bifurcation on node 10407. One arc is the continuation of a previous branch."
          },
          {
            "id": 83418,
            "message": "INFO: Bifurcation on node 1972. One arc is the continuation of a previous branch."
          },
          {
            "id": 83419,
            "message": "INFO: Bifurcation on node 14046. One arc is the continuation of a previous branch."
          },
          {
            "id": 83420,
            "message": "INFO: Bifurcation on node 14051. One arc is the continuation of a previous branch."
          },
          {
            "id": 83421,
            "message": "INFO: Bifurcation on node 14052. One arc is the continuation of a previous branch."
          },
          {
            "id": 83422,
            "message": "INFO: Bifurcation on node 103146. One arc is the continuation of a previous branch."
          },
          {
            "id": 83423,
            "message": "INFO: Bifurcation on node 103149. One arc is the continuation of a previous branch."
          },
          {
            "id": 83424,
            "message": "INFO: Bifurcation on node 14053. One arc is the continuation of a previous branch."
          },
          {
            "id": 83425,
            "message": "INFO: Bifurcation on node 14050. One arc is the continuation of a previous branch."
          },
          {
            "id": 83426,
            "message": "INFO: Bifurcation on node 102450. One arc is the continuation of a previous branch."
          },
          {
            "id": 83427,
            "message": "INFO: Bifurcation on node 102453. One arc is the continuation of a previous branch."
          },
          {
            "id": 83428,
            "message": "INFO: Bifurcation on node 102456. One arc is the continuation of a previous branch."
          },
          {
            "id": 83429,
            "message": "INFO: Bifurcation on node 32908. One arc is the continuation of a previous branch."
          },
          {
            "id": 83430,
            "message": "INFO: Bifurcation on node 32909. One arc is the continuation of a previous branch."
          },
          {
            "id": 83431,
            "message": "INFO: Bifurcation on node 5316. One arc is the continuation of a previous branch."
          },
          {
            "id": 83432,
            "message": "INFO: Bifurcation on node 32978. One arc is the continuation of a previous branch."
          },
          {
            "id": 83433,
            "message": "INFO: Bifurcation on node 32979. One arc is the continuation of a previous branch."
          },
          {
            "id": 83434,
            "message": "INFO: Bifurcation on node 32961. One arc is the continuation of a previous branch."
          },
          {
            "id": 83435,
            "message": "INFO: Bifurcation on node 32960. One arc is the continuation of a previous branch."
          },
          {
            "id": 83436,
            "message": "INFO: Bifurcation on node 32959. One arc is the continuation of a previous branch."
          },
          {
            "id": 83437,
            "message": "INFO: Bifurcation on node 32950. One arc is the continuation of a previous branch."
          },
          {
            "id": 83438,
            "message": "INFO: Bifurcation on node 32951. One arc is the continuation of a previous branch."
          },
          {
            "id": 83439,
            "message": "INFO: Bifurcation on node 32981. One arc is the continuation of a previous branch."
          },
          {
            "id": 83440,
            "message": "INFO: Bifurcation on node 5318. One arc is the continuation of a previous branch."
          },
          {
            "id": 83441,
            "message": "INFO: Bifurcation on node 103182. One arc is the continuation of a previous branch."
          },
          {
            "id": 83442,
            "message": "INFO: Bifurcation on node 32980. One arc is the continuation of a previous branch."
          },
          {
            "id": 83443,
            "message": "INFO: Bifurcation on node 32953. One arc is the continuation of a previous branch."
          },
          {
            "id": 83444,
            "message": "INFO: Bifurcation on node 32952. One arc is the continuation of a previous branch."
          },
          {
            "id": 83445,
            "message": "INFO: Bifurcation on node 33388. One arc is the continuation of a previous branch."
          },
          {
            "id": 83446,
            "message": "INFO: Bifurcation on node 102683. One arc is the continuation of a previous branch."
          },
          {
            "id": 83447,
            "message": "INFO: Bifurcation on node 33387. One arc is the continuation of a previous branch."
          },
          {
            "id": 83448,
            "message": "INFO: Bifurcation on node 33426. One arc is the continuation of a previous branch."
          },
          {
            "id": 83449,
            "message": "INFO: Bifurcation on node 32376. One arc is the continuation of a previous branch."
          },
          {
            "id": 83450,
            "message": "INFO: Bifurcation on node 32375. One arc is the continuation of a previous branch."
          },
          {
            "id": 83451,
            "message": "INFO: Bifurcation on node 32374. One arc is the continuation of a previous branch."
          },
          {
            "id": 83452,
            "message": "INFO: Bifurcation on node 32373. One arc is the continuation of a previous branch."
          },
          {
            "id": 83453,
            "message": "INFO: Bifurcation on node 32581. One arc is the continuation of a previous branch."
          },
          {
            "id": 83454,
            "message": "INFO: Bifurcation on node 32583. One arc is the continuation of a previous branch."
          },
          {
            "id": 83455,
            "message": "INFO: Bifurcation on node 33425. One arc is the continuation of a previous branch."
          },
          {
            "id": 83456,
            "message": "INFO: Bifurcation on node 33424. One arc is the continuation of a previous branch."
          },
          {
            "id": 83457,
            "message": "INFO: Bifurcation on node 33423. One arc is the continuation of a previous branch."
          },
          {
            "id": 83458,
            "message": "INFO: Bifurcation on node 33422. One arc is the continuation of a previous branch."
          },
          {
            "id": 83459,
            "message": "INFO: Bifurcation on node 33421. One arc is the continuation of a previous branch."
          },
          {
            "id": 83460,
            "message": "INFO: Bifurcation on node 33402. One arc is the continuation of a previous branch."
          },
          {
            "id": 83461,
            "message": "INFO: Bifurcation on node 33401. One arc is the continuation of a previous branch."
          },
          {
            "id": 83462,
            "message": "INFO: Bifurcation on node 33400. One arc is the continuation of a previous branch."
          },
          {
            "id": 83463,
            "message": "INFO: Bifurcation on node 33399. One arc is the continuation of a previous branch."
          },
          {
            "id": 83464,
            "message": "INFO: Bifurcation on node 33398. One arc is the continuation of a previous branch."
          },
          {
            "id": 83465,
            "message": "INFO: Bifurcation on node 33397. One arc is the continuation of a previous branch."
          },
          {
            "id": 83466,
            "message": "INFO: Bifurcation on node 33396. One arc is the continuation of a previous branch."
          },
          {
            "id": 83467,
            "message": "INFO: Bifurcation on node 32466. One arc is the continuation of a previous branch."
          },
          {
            "id": 83468,
            "message": "INFO: Bifurcation on node 32467. One arc is the continuation of a previous branch."
          },
          {
            "id": 83469,
            "message": "INFO: Bifurcation on node 32465. One arc is the continuation of a previous branch."
          },
          {
            "id": 83470,
            "message": "INFO: Bifurcation on node 32464. One arc is the continuation of a previous branch."
          },
          {
            "id": 83471,
            "message": "INFO: Bifurcation on node 33386. One arc is the continuation of a previous branch."
          },
          {
            "id": 83472,
            "message": "INFO: Bifurcation on node 14358. One arc is the continuation of a previous branch."
          },
          {
            "id": 83473,
            "message": "INFO: Bifurcation on node 14361. One arc is the continuation of a previous branch."
          },
          {
            "id": 83474,
            "message": "INFO: Bifurcation on node 32321. One arc is the continuation of a previous branch."
          },
          {
            "id": 83475,
            "message": "INFO: Bifurcation on node 14037. One arc is the continuation of a previous branch."
          },
          {
            "id": 83476,
            "message": "INFO: Bifurcation on node 14038. One arc is the continuation of a previous branch."
          },
          {
            "id": 83477,
            "message": "INFO: Bifurcation on node 32320. One arc is the continuation of a previous branch."
          },
          {
            "id": 83478,
            "message": "INFO: Bifurcation on node 33057. One arc is the continuation of a previous branch."
          },
          {
            "id": 83479,
            "message": "INFO: Bifurcation on node 4420. One arc is the continuation of a previous branch."
          },
          {
            "id": 83480,
            "message": "INFO: Bifurcation on node 32294. One arc is the continuation of a previous branch."
          },
          {
            "id": 83481,
            "message": "INFO: Bifurcation on node 32279. One arc is the continuation of a previous branch."
          },
          {
            "id": 83482,
            "message": "INFO: Bifurcation on node 32305. One arc is the continuation of a previous branch."
          },
          {
            "id": 83483,
            "message": "INFO: Bifurcation on node 32304. One arc is the continuation of a previous branch."
          },
          {
            "id": 83484,
            "message": "INFO: Bifurcation on node 32303. One arc is the continuation of a previous branch."
          },
          {
            "id": 83485,
            "message": "INFO: Bifurcation on node 32302. One arc is the continuation of a previous branch."
          },
          {
            "id": 83486,
            "message": "INFO: Bifurcation on node 32270. One arc is the continuation of a previous branch."
          },
          {
            "id": 83487,
            "message": "INFO: Bifurcation on node 32883. One arc is the continuation of a previous branch."
          },
          {
            "id": 83488,
            "message": "INFO: Bifurcation on node 32775. One arc is the continuation of a previous branch."
          },
          {
            "id": 83489,
            "message": "INFO: Bifurcation on node 32478. One arc is the continuation of a previous branch."
          },
          {
            "id": 83490,
            "message": "INFO: Bifurcation on node 2668. One arc is the continuation of a previous branch."
          },
          {
            "id": 83491,
            "message": "INFO: Bifurcation on node 33076. One arc is the continuation of a previous branch."
          },
          {
            "id": 83492,
            "message": "INFO: Bifurcation on node 13845. One arc is the continuation of a previous branch."
          },
          {
            "id": 83493,
            "message": "INFO: Bifurcation on node 6940. One arc is the continuation of a previous branch."
          },
          {
            "id": 83494,
            "message": "INFO: Bifurcation on node 33097. One arc is the continuation of a previous branch."
          },
          {
            "id": 83495,
            "message": "INFO: Bifurcation on node 33096. One arc is the continuation of a previous branch."
          },
          {
            "id": 83496,
            "message": "INFO: Bifurcation on node 27303. One arc is the continuation of a previous branch."
          },
          {
            "id": 83497,
            "message": "INFO: Bifurcation on node 32800. One arc is the continuation of a previous branch."
          },
          {
            "id": 83498,
            "message": "INFO: Bifurcation on node 32765. One arc is the continuation of a previous branch."
          },
          {
            "id": 83499,
            "message": "INFO: Bifurcation on node 33800. One arc is the continuation of a previous branch."
          },
          {
            "id": 83500,
            "message": "INFO: Bifurcation on node 33771. One arc is the continuation of a previous branch."
          },
          {
            "id": 83501,
            "message": "INFO: Bifurcation on node 103254. One arc is the continuation of a previous branch."
          },
          {
            "id": 83502,
            "message": "INFO: Bifurcation on node 33249. One arc is the continuation of a previous branch."
          },
          {
            "id": 83503,
            "message": "INFO: Bifurcation on node 33222. One arc is the continuation of a previous branch."
          },
          {
            "id": 83504,
            "message": "INFO: Bifurcation on node 32690. One arc is the continuation of a previous branch."
          },
          {
            "id": 83505,
            "message": "INFO: Bifurcation on node 32691. One arc is the continuation of a previous branch."
          },
          {
            "id": 83506,
            "message": "INFO: Bifurcation on node 33248. One arc is the continuation of a previous branch."
          },
          {
            "id": 83507,
            "message": "INFO: Bifurcation on node 33247. One arc is the continuation of a previous branch."
          },
          {
            "id": 83508,
            "message": "INFO: Bifurcation on node 33246. One arc is the continuation of a previous branch."
          },
          {
            "id": 83509,
            "message": "INFO: Bifurcation on node 33245. One arc is the continuation of a previous branch."
          },
          {
            "id": 83510,
            "message": "INFO: Bifurcation on node 33244. One arc is the continuation of a previous branch."
          },
          {
            "id": 83511,
            "message": "INFO: Bifurcation on node 33243. One arc is the continuation of a previous branch."
          },
          {
            "id": 83512,
            "message": "INFO: Bifurcation on node 14314. One arc is the continuation of a previous branch."
          },
          {
            "id": 83513,
            "message": "INFO: Bifurcation on node 14315. One arc is the continuation of a previous branch."
          },
          {
            "id": 83514,
            "message": "INFO: Bifurcation on node 33242. One arc is the continuation of a previous branch."
          },
          {
            "id": 83515,
            "message": "INFO: Bifurcation on node 33241. One arc is the continuation of a previous branch."
          },
          {
            "id": 83516,
            "message": "INFO: Bifurcation on node 33240. One arc is the continuation of a previous branch."
          },
          {
            "id": 83517,
            "message": "INFO: Bifurcation on node 33224. One arc is the continuation of a previous branch."
          },
          {
            "id": 83518,
            "message": "INFO: Bifurcation on node 32456. One arc is the continuation of a previous branch."
          },
          {
            "id": 83519,
            "message": "INFO: Bifurcation on node 32457. One arc is the continuation of a previous branch."
          },
          {
            "id": 83520,
            "message": "INFO: Bifurcation on node 32356. One arc is the continuation of a previous branch."
          },
          {
            "id": 83521,
            "message": "INFO: Bifurcation on node 33234. One arc is the continuation of a previous branch."
          },
          {
            "id": 83522,
            "message": "INFO: Bifurcation on node 33233. One arc is the continuation of a previous branch."
          },
          {
            "id": 83523,
            "message": "INFO: Bifurcation on node 33232. One arc is the continuation of a previous branch."
          },
          {
            "id": 83524,
            "message": "INFO: Bifurcation on node 33231. One arc is the continuation of a previous branch."
          },
          {
            "id": 83525,
            "message": "INFO: Bifurcation on node 33230. One arc is the continuation of a previous branch."
          },
          {
            "id": 83526,
            "message": "INFO: Bifurcation on node 33229. One arc is the continuation of a previous branch."
          },
          {
            "id": 83527,
            "message": "INFO: Bifurcation on node 33228. One arc is the continuation of a previous branch."
          },
          {
            "id": 83528,
            "message": "INFO: Bifurcation on node 33227. One arc is the continuation of a previous branch."
          },
          {
            "id": 83529,
            "message": "INFO: Bifurcation on node 33361. One arc is the continuation of a previous branch."
          },
          {
            "id": 83530,
            "message": "INFO: Bifurcation on node 33360. One arc is the continuation of a previous branch."
          },
          {
            "id": 83531,
            "message": "INFO: Bifurcation on node 33358. One arc is the continuation of a previous branch."
          },
          {
            "id": 83532,
            "message": "INFO: Bifurcation on node 33357. One arc is the continuation of a previous branch."
          },
          {
            "id": 83533,
            "message": "INFO: Bifurcation on node 33356. One arc is the continuation of a previous branch."
          },
          {
            "id": 83534,
            "message": "INFO: Bifurcation on node 33355. One arc is the continuation of a previous branch."
          },
          {
            "id": 83535,
            "message": "INFO: Bifurcation on node 33353. One arc is the continuation of a previous branch."
          },
          {
            "id": 83536,
            "message": "INFO: Bifurcation on node 33351. One arc is the continuation of a previous branch."
          },
          {
            "id": 83537,
            "message": "INFO: Bifurcation on node 33349. One arc is the continuation of a previous branch."
          },
          {
            "id": 83538,
            "message": "INFO: Bifurcation on node 33347. One arc is the continuation of a previous branch."
          },
          {
            "id": 83539,
            "message": "INFO: Bifurcation on node 33345. One arc is the continuation of a previous branch."
          },
          {
            "id": 83540,
            "message": "INFO: Bifurcation on node 33343. One arc is the continuation of a previous branch."
          },
          {
            "id": 83541,
            "message": "INFO: Bifurcation on node 33341. One arc is the continuation of a previous branch."
          },
          {
            "id": 83542,
            "message": "INFO: Bifurcation on node 33325. One arc is the continuation of a previous branch."
          },
          {
            "id": 83543,
            "message": "INFO: Bifurcation on node 14349. One arc is the continuation of a previous branch."
          },
          {
            "id": 83544,
            "message": "INFO: Bifurcation on node 33328. One arc is the continuation of a previous branch."
          },
          {
            "id": 83545,
            "message": "INFO: Bifurcation on node 1715. One arc is the continuation of a previous branch."
          },
          {
            "id": 83546,
            "message": "INFO: Bifurcation on node 33102. One arc is the continuation of a previous branch."
          },
          {
            "id": 83547,
            "message": "INFO: Bifurcation on node 6531. One arc is the continuation of a previous branch."
          },
          {
            "id": 83548,
            "message": "INFO: Bifurcation on node 33093. One arc is the continuation of a previous branch."
          },
          {
            "id": 83549,
            "message": "INFO: Bifurcation on node 32905. One arc is the continuation of a previous branch."
          },
          {
            "id": 83550,
            "message": "INFO: Bifurcation on node 32933. One arc is the continuation of a previous branch."
          },
          {
            "id": 83551,
            "message": "INFO: Bifurcation on node 32934. One arc is the continuation of a previous branch."
          },
          {
            "id": 83552,
            "message": "INFO: Bifurcation on node 32984. One arc is the continuation of a previous branch."
          },
          {
            "id": 83553,
            "message": "INFO: Bifurcation on node 32985. One arc is the continuation of a previous branch."
          },
          {
            "id": 83554,
            "message": "INFO: Bifurcation on node 32975. One arc is the continuation of a previous branch."
          },
          {
            "id": 83555,
            "message": "INFO: Bifurcation on node 32974. One arc is the continuation of a previous branch."
          },
          {
            "id": 83556,
            "message": "INFO: Bifurcation on node 32972. One arc is the continuation of a previous branch."
          },
          {
            "id": 83557,
            "message": "INFO: Bifurcation on node 32593. One arc is the continuation of a previous branch."
          },
          {
            "id": 83558,
            "message": "INFO: Bifurcation on node 32591. One arc is the continuation of a previous branch."
          },
          {
            "id": 83559,
            "message": "INFO: Bifurcation on node 102665. One arc is the continuation of a previous branch."
          },
          {
            "id": 83560,
            "message": "INFO: Bifurcation on node 103606. One arc is the continuation of a previous branch."
          },
          {
            "id": 83561,
            "message": "INFO: Bifurcation on node 103603. One arc is the continuation of a previous branch."
          },
          {
            "id": 83562,
            "message": "INFO: Bifurcation on node 102671. One arc is the continuation of a previous branch."
          },
          {
            "id": 83563,
            "message": "INFO: Bifurcation on node 32842. One arc is the continuation of a previous branch."
          },
          {
            "id": 83564,
            "message": "INFO: Bifurcation on node 10140. One arc is the continuation of a previous branch."
          },
          {
            "id": 83565,
            "message": "INFO: Bifurcation on node 102692. One arc is the continuation of a previous branch."
          },
          {
            "id": 83566,
            "message": "INFO: Bifurcation on node 32267. One arc is the continuation of a previous branch."
          },
          {
            "id": 83567,
            "message": "INFO: Bifurcation on node 32835. One arc is the continuation of a previous branch."
          },
          {
            "id": 83568,
            "message": "INFO: Bifurcation on node 32813. One arc is the continuation of a previous branch."
          },
          {
            "id": 83569,
            "message": "INFO: Bifurcation on node 32537. One arc is the continuation of a previous branch."
          },
          {
            "id": 83570,
            "message": "INFO: Bifurcation on node 102537. One arc is the continuation of a previous branch."
          },
          {
            "id": 83571,
            "message": "INFO: Bifurcation on node 33589. One arc is the continuation of a previous branch."
          },
          {
            "id": 83572,
            "message": "INFO: Bifurcation on node 33288. One arc is the continuation of a previous branch."
          },
          {
            "id": 83573,
            "message": "INFO: Bifurcation on node 5854. One arc is the continuation of a previous branch."
          },
          {
            "id": 83574,
            "message": "INFO: Bifurcation on node 5778. One arc is the continuation of a previous branch."
          },
          {
            "id": 83575,
            "message": "INFO: Bifurcation on node 102971. One arc is the continuation of a previous branch."
          },
          {
            "id": 83576,
            "message": "INFO: Bifurcation on node 27524. One arc is the continuation of a previous branch."
          },
          {
            "id": 83577,
            "message": "INFO: Bifurcation on node 26855. One arc is the continuation of a previous branch."
          },
          {
            "id": 83578,
            "message": "INFO: Bifurcation on node 13821. One arc is the continuation of a previous branch."
          },
          {
            "id": 83579,
            "message": "INFO: Bifurcation on node 33375. One arc is the continuation of a previous branch."
          },
          {
            "id": 83580,
            "message": "INFO: Bifurcation on node 13823. One arc is the continuation of a previous branch."
          },
          {
            "id": 83581,
            "message": "INFO: Bifurcation on node 13824. One arc is the continuation of a previous branch."
          },
          {
            "id": 83582,
            "message": "INFO: Bifurcation on node 26907. One arc is the continuation of a previous branch."
          },
          {
            "id": 83583,
            "message": "INFO: Bifurcation on node 26906. One arc is the continuation of a previous branch."
          },
          {
            "id": 83584,
            "message": "INFO: Bifurcation on node 33373. One arc is the continuation of a previous branch."
          },
          {
            "id": 83585,
            "message": "INFO: Bifurcation on node 4267. One arc is the continuation of a previous branch."
          },
          {
            "id": 83586,
            "message": "INFO: Bifurcation on node 32770. One arc is the continuation of a previous branch."
          },
          {
            "id": 83587,
            "message": "INFO: Bifurcation on node 32768. One arc is the continuation of a previous branch."
          },
          {
            "id": 83588,
            "message": "INFO: Bifurcation on node 33030. One arc is the continuation of a previous branch."
          },
          {
            "id": 83589,
            "message": "INFO: Bifurcation on node 33031. One arc is the continuation of a previous branch."
          },
          {
            "id": 83590,
            "message": "INFO: Bifurcation on node 102504. One arc is the continuation of a previous branch."
          },
          {
            "id": 83591,
            "message": "INFO: Bifurcation on node 33333. One arc is the continuation of a previous branch."
          },
          {
            "id": 83592,
            "message": "INFO: Bifurcation on node 33362. One arc is the continuation of a previous branch."
          },
          {
            "id": 83593,
            "message": "INFO: Bifurcation on node 102510. One arc is the continuation of a previous branch."
          },
          {
            "id": 83594,
            "message": "INFO: Bifurcation on node 103536. One arc is the continuation of a previous branch."
          },
          {
            "id": 83595,
            "message": "INFO: Bifurcation on node 103533. One arc is the continuation of a previous branch."
          },
          {
            "id": 83596,
            "message": "INFO: Bifurcation on node 26931. One arc is the continuation of a previous branch."
          },
          {
            "id": 83597,
            "message": "INFO: Bifurcation on node 103528. One arc is the continuation of a previous branch."
          },
          {
            "id": 83598,
            "message": "INFO: Bifurcation on node 26892. One arc is the continuation of a previous branch."
          },
          {
            "id": 83599,
            "message": "INFO: Bifurcation on node 26893. One arc is the continuation of a previous branch."
          },
          {
            "id": 83600,
            "message": "INFO: Bifurcation on node 26894. One arc is the continuation of a previous branch."
          },
          {
            "id": 83601,
            "message": "INFO: Bifurcation on node 26895. One arc is the continuation of a previous branch."
          },
          {
            "id": 83602,
            "message": "INFO: Bifurcation on node 26896. One arc is the continuation of a previous branch."
          },
          {
            "id": 83603,
            "message": "INFO: Bifurcation on node 26897. One arc is the continuation of a previous branch."
          },
          {
            "id": 83604,
            "message": "INFO: Bifurcation on node 32904. One arc is the continuation of a previous branch."
          },
          {
            "id": 83605,
            "message": "INFO: Bifurcation on node 10869. One arc is the continuation of a previous branch."
          },
          {
            "id": 83606,
            "message": "INFO: Bifurcation on node 10563. One arc is the continuation of a previous branch."
          },
          {
            "id": 83607,
            "message": "INFO: Bifurcation on node 10564. One arc is the continuation of a previous branch."
          },
          {
            "id": 83608,
            "message": "INFO: Bifurcation on node 33570. One arc is the continuation of a previous branch."
          },
          {
            "id": 83609,
            "message": "INFO: Bifurcation on node 33574. One arc is the continuation of a previous branch."
          },
          {
            "id": 83610,
            "message": "INFO: Bifurcation on node 32745. One arc is the continuation of a previous branch."
          },
          {
            "id": 83611,
            "message": "INFO: Bifurcation on node 33523. One arc is the continuation of a previous branch."
          },
          {
            "id": 83612,
            "message": "INFO: Bifurcation on node 33203. One arc is the continuation of a previous branch."
          },
          {
            "id": 83613,
            "message": "INFO: Bifurcation on node 33616. One arc is the continuation of a previous branch."
          },
          {
            "id": 83614,
            "message": "INFO: Bifurcation on node 33617. One arc is the continuation of a previous branch."
          },
          {
            "id": 83615,
            "message": "INFO: Bifurcation on node 32176. One arc is the continuation of a previous branch."
          },
          {
            "id": 83616,
            "message": "INFO: Bifurcation on node 103568. One arc is the continuation of a previous branch."
          },
          {
            "id": 83617,
            "message": "INFO: Bifurcation on node 13707. One arc is the continuation of a previous branch."
          },
          {
            "id": 83618,
            "message": "INFO: Bifurcation on node 13706. One arc is the continuation of a previous branch."
          },
          {
            "id": 83619,
            "message": "INFO: Bifurcation on node 32211. One arc is the continuation of a previous branch."
          },
          {
            "id": 83620,
            "message": "INFO: Bifurcation on node 6558. One arc is the continuation of a previous branch."
          },
          {
            "id": 83621,
            "message": "INFO: Bifurcation on node 6559. One arc is the continuation of a previous branch."
          },
          {
            "id": 83622,
            "message": "INFO: Bifurcation on node 6560. One arc is the continuation of a previous branch."
          },
          {
            "id": 83623,
            "message": "INFO: Bifurcation on node 6561. One arc is the continuation of a previous branch."
          },
          {
            "id": 83624,
            "message": "INFO: Bifurcation on node 102777. One arc is the continuation of a previous branch."
          },
          {
            "id": 83625,
            "message": "INFO: Bifurcation on node 8574. One arc is the continuation of a previous branch."
          },
          {
            "id": 83626,
            "message": "INFO: Bifurcation on node 8571. One arc is the continuation of a previous branch."
          },
          {
            "id": 83627,
            "message": "INFO: Bifurcation on node 8555. One arc is the continuation of a previous branch."
          },
          {
            "id": 83628,
            "message": "INFO: Bifurcation on node 8554. One arc is the continuation of a previous branch."
          },
          {
            "id": 83629,
            "message": "INFO: Bifurcation on node 32079. One arc is the continuation of a previous branch."
          },
          {
            "id": 83630,
            "message": "INFO: Bifurcation on node 102501. One arc is the continuation of a previous branch."
          },
          {
            "id": 83631,
            "message": "INFO: Bifurcation on node 33062. One arc is the continuation of a previous branch."
          },
          {
            "id": 83632,
            "message": "INFO: Bifurcation on node 10510. One arc is the continuation of a previous branch."
          },
          {
            "id": 83633,
            "message": "INFO: Bifurcation on node 10511. One arc is the continuation of a previous branch."
          },
          {
            "id": 83634,
            "message": "INFO: Bifurcation on node 32920. One arc is the continuation of a previous branch."
          },
          {
            "id": 83635,
            "message": "INFO: Bifurcation on node 32919. One arc is the continuation of a previous branch."
          },
          {
            "id": 83636,
            "message": "INFO: Bifurcation on node 10535. One arc is the continuation of a previous branch."
          },
          {
            "id": 83637,
            "message": "INFO: Bifurcation on node 10536. One arc is the continuation of a previous branch."
          },
          {
            "id": 83638,
            "message": "INFO: Bifurcation on node 10546. One arc is the continuation of a previous branch."
          },
          {
            "id": 83639,
            "message": "INFO: Bifurcation on node 14003. One arc is the continuation of a previous branch."
          },
          {
            "id": 83640,
            "message": "INFO: Bifurcation on node 102498. One arc is the continuation of a previous branch."
          },
          {
            "id": 83641,
            "message": "INFO: Bifurcation on node 33623. One arc is the continuation of a previous branch."
          },
          {
            "id": 83642,
            "message": "INFO: Bifurcation on node 32568. One arc is the continuation of a previous branch."
          },
          {
            "id": 83643,
            "message": "INFO: Bifurcation on node 32566. One arc is the continuation of a previous branch."
          },
          {
            "id": 83644,
            "message": "INFO: Bifurcation on node 33611. One arc is the continuation of a previous branch."
          },
          {
            "id": 83645,
            "message": "INFO: Bifurcation on node 32798. One arc is the continuation of a previous branch."
          },
          {
            "id": 83646,
            "message": "INFO: Bifurcation on node 32916. One arc is the continuation of a previous branch."
          },
          {
            "id": 83647,
            "message": "INFO: Bifurcation on node 10604. One arc is the continuation of a previous branch."
          },
          {
            "id": 83648,
            "message": "INFO: Bifurcation on node 28336. One arc is the continuation of a previous branch."
          },
          {
            "id": 83649,
            "message": "INFO: Bifurcation on node 14033. One arc is the continuation of a previous branch."
          },
          {
            "id": 83650,
            "message": "INFO: Bifurcation on node 27880. One arc is the continuation of a previous branch."
          },
          {
            "id": 83651,
            "message": "INFO: Bifurcation on node 7784. One arc is the continuation of a previous branch."
          },
          {
            "id": 83652,
            "message": "INFO: Bifurcation on node 7790. One arc is the continuation of a previous branch."
          },
          {
            "id": 83653,
            "message": "INFO: Bifurcation on node 7789. One arc is the continuation of a previous branch."
          },
          {
            "id": 83654,
            "message": "INFO: Bifurcation on node 14117. One arc is the continuation of a previous branch."
          },
          {
            "id": 83655,
            "message": "INFO: Bifurcation on node 32801. One arc is the continuation of a previous branch."
          },
          {
            "id": 83656,
            "message": "INFO: Bifurcation on node 14055. One arc is the continuation of a previous branch."
          },
          {
            "id": 83657,
            "message": "INFO: Bifurcation on node 33352. One arc is the continuation of a previous branch."
          },
          {
            "id": 83658,
            "message": "INFO: Bifurcation on node 10864. One arc is the continuation of a previous branch."
          },
          {
            "id": 83659,
            "message": "INFO: Bifurcation on node 10865. One arc is the continuation of a previous branch."
          },
          {
            "id": 83660,
            "message": "INFO: Bifurcation on node 32824. One arc is the continuation of a previous branch."
          },
          {
            "id": 83661,
            "message": "INFO: Bifurcation on node 13680. One arc is the continuation of a previous branch."
          },
          {
            "id": 83662,
            "message": "INFO: Bifurcation on node 13685. One arc is the continuation of a previous branch."
          },
          {
            "id": 83663,
            "message": "INFO: Bifurcation on node 13684. One arc is the continuation of a previous branch."
          },
          {
            "id": 83664,
            "message": "INFO: Bifurcation on node 13681. One arc is the continuation of a previous branch."
          },
          {
            "id": 83665,
            "message": "INFO: Bifurcation on node 32832. One arc is the continuation of a previous branch."
          },
          {
            "id": 83666,
            "message": "INFO: Bifurcation on node 103220. One arc is the continuation of a previous branch."
          },
          {
            "id": 83667,
            "message": "INFO: Bifurcation on node 33380. One arc is the continuation of a previous branch."
          },
          {
            "id": 83668,
            "message": "INFO: Bifurcation on node 33409. One arc is the continuation of a previous branch."
          },
          {
            "id": 83669,
            "message": "INFO: Bifurcation on node 103318. One arc is the continuation of a previous branch."
          },
          {
            "id": 83670,
            "message": "INFO: Bifurcation on node 33408. One arc is the continuation of a previous branch."
          },
          {
            "id": 83671,
            "message": "INFO: Bifurcation on node 33621. One arc is the continuation of a previous branch."
          },
          {
            "id": 83672,
            "message": "INFO: Bifurcation on node 4395. One arc is the continuation of a previous branch."
          },
          {
            "id": 83673,
            "message": "INFO: Bifurcation on node 32836. One arc is the continuation of a previous branch."
          },
          {
            "id": 83674,
            "message": "INFO: Bifurcation on node 4404. One arc is the continuation of a previous branch."
          },
          {
            "id": 83675,
            "message": "INFO: Bifurcation on node 32370. One arc is the continuation of a previous branch."
          },
          {
            "id": 83676,
            "message": "INFO: Bifurcation on node 32369. One arc is the continuation of a previous branch."
          },
          {
            "id": 83677,
            "message": "INFO: Bifurcation on node 4409. One arc is the continuation of a previous branch."
          },
          {
            "id": 83678,
            "message": "INFO: Bifurcation on node 27815. One arc is the continuation of a previous branch."
          },
          {
            "id": 83679,
            "message": "INFO: Bifurcation on node 4089. One arc is the continuation of a previous branch."
          },
          {
            "id": 83680,
            "message": "INFO: Bifurcation on node 33619. One arc is the continuation of a previous branch."
          },
          {
            "id": 83681,
            "message": "INFO: Bifurcation on node 33618. One arc is the continuation of a previous branch."
          },
          {
            "id": 83682,
            "message": "INFO: Bifurcation on node 103405. One arc is the continuation of a previous branch."
          },
          {
            "id": 83683,
            "message": "INFO: Bifurcation on node 33393. One arc is the continuation of a previous branch."
          },
          {
            "id": 83684,
            "message": "INFO: Bifurcation on node 33392. One arc is the continuation of a previous branch."
          },
          {
            "id": 83685,
            "message": "INFO: Bifurcation on node 4414. One arc is the continuation of a previous branch."
          },
          {
            "id": 83686,
            "message": "INFO: Bifurcation on node 33390. One arc is the continuation of a previous branch."
          },
          {
            "id": 83687,
            "message": "INFO: Bifurcation on node 33389. One arc is the continuation of a previous branch."
          },
          {
            "id": 83688,
            "message": "INFO: Bifurcation on node 32372. One arc is the continuation of a previous branch."
          },
          {
            "id": 83689,
            "message": "INFO: Bifurcation on node 32225. One arc is the continuation of a previous branch."
          },
          {
            "id": 83690,
            "message": "INFO: Bifurcation on node 14060. One arc is the continuation of a previous branch."
          },
          {
            "id": 83691,
            "message": "INFO: Bifurcation on node 32547. One arc is the continuation of a previous branch."
          },
          {
            "id": 83692,
            "message": "INFO: Bifurcation on node 32231. One arc is the continuation of a previous branch."
          },
          {
            "id": 83693,
            "message": "INFO: Bifurcation on node 32565. One arc is the continuation of a previous branch."
          },
          {
            "id": 83694,
            "message": "INFO: Bifurcation on node 32567. One arc is the continuation of a previous branch."
          },
          {
            "id": 83695,
            "message": "INFO: Bifurcation on node 33575. One arc is the continuation of a previous branch."
          },
          {
            "id": 83696,
            "message": "INFO: Bifurcation on node 33573. One arc is the continuation of a previous branch."
          },
          {
            "id": 83697,
            "message": "INFO: Bifurcation on node 33571. One arc is the continuation of a previous branch."
          },
          {
            "id": 83698,
            "message": "INFO: Bifurcation on node 33569. One arc is the continuation of a previous branch."
          },
          {
            "id": 83699,
            "message": "INFO: Bifurcation on node 33379. One arc is the continuation of a previous branch."
          },
          {
            "id": 83700,
            "message": "INFO: Bifurcation on node 4434. One arc is the continuation of a previous branch."
          },
          {
            "id": 83701,
            "message": "INFO: Bifurcation on node 33368. One arc is the continuation of a previous branch."
          },
          {
            "id": 83702,
            "message": "INFO: Bifurcation on node 33364. One arc is the continuation of a previous branch."
          },
          {
            "id": 83703,
            "message": "INFO: Bifurcation on node 33366. One arc is the continuation of a previous branch."
          },
          {
            "id": 83704,
            "message": "INFO: Bifurcation on node 33383. One arc is the continuation of a previous branch."
          },
          {
            "id": 83705,
            "message": "INFO: Bifurcation on node 14061. One arc is the continuation of a previous branch."
          },
          {
            "id": 83706,
            "message": "INFO: Bifurcation on node 14062. One arc is the continuation of a previous branch."
          },
          {
            "id": 83707,
            "message": "INFO: Bifurcation on node 14063. One arc is the continuation of a previous branch."
          },
          {
            "id": 83708,
            "message": "INFO: Bifurcation on node 14064. One arc is the continuation of a previous branch."
          },
          {
            "id": 83709,
            "message": "INFO: Bifurcation on node 32224. One arc is the continuation of a previous branch."
          },
          {
            "id": 83710,
            "message": "INFO: Bifurcation on node 32223. One arc is the continuation of a previous branch."
          },
          {
            "id": 83711,
            "message": "INFO: Bifurcation on node 32222. One arc is the continuation of a previous branch."
          },
          {
            "id": 83712,
            "message": "INFO: Bifurcation on node 4439. One arc is the continuation of a previous branch."
          },
          {
            "id": 83713,
            "message": "INFO: Bifurcation on node 32245. One arc is the continuation of a previous branch."
          },
          {
            "id": 83714,
            "message": "INFO: Bifurcation on node 32243. One arc is the continuation of a previous branch."
          },
          {
            "id": 83715,
            "message": "INFO: Bifurcation on node 32236. One arc is the continuation of a previous branch."
          },
          {
            "id": 83716,
            "message": "INFO: Bifurcation on node 32235. One arc is the continuation of a previous branch."
          },
          {
            "id": 83717,
            "message": "INFO: Bifurcation on node 32234. One arc is the continuation of a previous branch."
          },
          {
            "id": 83718,
            "message": "INFO: Bifurcation on node 32388. One arc is the continuation of a previous branch."
          },
          {
            "id": 83719,
            "message": "INFO: Bifurcation on node 32389. One arc is the continuation of a previous branch."
          },
          {
            "id": 83720,
            "message": "INFO: Bifurcation on node 32387. One arc is the continuation of a previous branch."
          },
          {
            "id": 83721,
            "message": "INFO: Bifurcation on node 32386. One arc is the continuation of a previous branch."
          },
          {
            "id": 83722,
            "message": "INFO: Bifurcation on node 32385. One arc is the continuation of a previous branch."
          },
          {
            "id": 83723,
            "message": "INFO: Bifurcation on node 32384. One arc is the continuation of a previous branch."
          },
          {
            "id": 83724,
            "message": "INFO: Bifurcation on node 4591. One arc is the continuation of a previous branch."
          },
          {
            "id": 83725,
            "message": "INFO: Bifurcation on node 32229. One arc is the continuation of a previous branch."
          },
          {
            "id": 83726,
            "message": "INFO: Bifurcation on node 32230. One arc is the continuation of a previous branch."
          },
          {
            "id": 83727,
            "message": "INFO: Bifurcation on node 32228. One arc is the continuation of a previous branch."
          },
          {
            "id": 83728,
            "message": "INFO: Bifurcation on node 102689. One arc is the continuation of a previous branch."
          },
          {
            "id": 83729,
            "message": "INFO: Bifurcation on node 102695. One arc is the continuation of a previous branch."
          },
          {
            "id": 83730,
            "message": "INFO: Bifurcation on node 32227. One arc is the continuation of a previous branch."
          },
          {
            "id": 83731,
            "message": "INFO: Bifurcation on node 33472. One arc is the continuation of a previous branch."
          },
          {
            "id": 83732,
            "message": "INFO: Bifurcation on node 32390. One arc is the continuation of a previous branch."
          },
          {
            "id": 83733,
            "message": "INFO: Bifurcation on node 33718. One arc is the continuation of a previous branch."
          },
          {
            "id": 83734,
            "message": "INFO: Bifurcation on node 33482. One arc is the continuation of a previous branch."
          },
          {
            "id": 83735,
            "message": "INFO: Bifurcation on node 33480. One arc is the continuation of a previous branch."
          },
          {
            "id": 83736,
            "message": "INFO: Bifurcation on node 33481. One arc is the continuation of a previous branch."
          },
          {
            "id": 83737,
            "message": "INFO: Bifurcation on node 33479. One arc is the continuation of a previous branch."
          },
          {
            "id": 83738,
            "message": "INFO: Bifurcation on node 33478. One arc is the continuation of a previous branch."
          },
          {
            "id": 83739,
            "message": "INFO: Bifurcation on node 33477. One arc is the continuation of a previous branch."
          },
          {
            "id": 83740,
            "message": "INFO: Bifurcation on node 33464. One arc is the continuation of a previous branch."
          },
          {
            "id": 83741,
            "message": "INFO: Bifurcation on node 33332. One arc is the continuation of a previous branch."
          },
          {
            "id": 83742,
            "message": "INFO: Bifurcation on node 33451. One arc is the continuation of a previous branch."
          },
          {
            "id": 83743,
            "message": "INFO: Bifurcation on node 33485. One arc is the continuation of a previous branch."
          },
          {
            "id": 83744,
            "message": "INFO: Bifurcation on node 33486. One arc is the continuation of a previous branch."
          },
          {
            "id": 83745,
            "message": "INFO: Bifurcation on node 33476. One arc is the continuation of a previous branch."
          },
          {
            "id": 83746,
            "message": "INFO: Bifurcation on node 33475. One arc is the continuation of a previous branch."
          },
          {
            "id": 83747,
            "message": "INFO: Bifurcation on node 33474. One arc is the continuation of a previous branch."
          },
          {
            "id": 83748,
            "message": "INFO: Bifurcation on node 33473. One arc is the continuation of a previous branch."
          },
          {
            "id": 83749,
            "message": "INFO: Bifurcation on node 33487. One arc is the continuation of a previous branch."
          },
          {
            "id": 83750,
            "message": "INFO: Bifurcation on node 33510. One arc is the continuation of a previous branch."
          },
          {
            "id": 83751,
            "message": "INFO: Bifurcation on node 33511. One arc is the continuation of a previous branch."
          },
          {
            "id": 83752,
            "message": "INFO: Bifurcation on node 33450. One arc is the continuation of a previous branch."
          },
          {
            "id": 83753,
            "message": "INFO: Bifurcation on node 33449. One arc is the continuation of a previous branch."
          },
          {
            "id": 83754,
            "message": "INFO: Bifurcation on node 33448. One arc is the continuation of a previous branch."
          },
          {
            "id": 83755,
            "message": "INFO: Bifurcation on node 33444. One arc is the continuation of a previous branch."
          },
          {
            "id": 83756,
            "message": "INFO: Bifurcation on node 32474. One arc is the continuation of a previous branch."
          },
          {
            "id": 83757,
            "message": "INFO: Bifurcation on node 32473. One arc is the continuation of a previous branch."
          },
          {
            "id": 83758,
            "message": "INFO: Bifurcation on node 33445. One arc is the continuation of a previous branch."
          },
          {
            "id": 83759,
            "message": "INFO: Bifurcation on node 33446. One arc is the continuation of a previous branch."
          },
          {
            "id": 83760,
            "message": "INFO: Bifurcation on node 33447. One arc is the continuation of a previous branch."
          },
          {
            "id": 83761,
            "message": "INFO: Bifurcation on node 33443. One arc is the continuation of a previous branch."
          },
          {
            "id": 83762,
            "message": "INFO: Bifurcation on node 33489. One arc is the continuation of a previous branch."
          },
          {
            "id": 83763,
            "message": "INFO: Bifurcation on node 33490. One arc is the continuation of a previous branch."
          },
          {
            "id": 83764,
            "message": "INFO: Bifurcation on node 33427. One arc is the continuation of a previous branch."
          },
          {
            "id": 83765,
            "message": "INFO: Bifurcation on node 33457. One arc is the continuation of a previous branch."
          },
          {
            "id": 83766,
            "message": "INFO: Bifurcation on node 102680. One arc is the continuation of a previous branch."
          },
          {
            "id": 83767,
            "message": "INFO: Bifurcation on node 102677. One arc is the continuation of a previous branch."
          },
          {
            "id": 83768,
            "message": "INFO: Bifurcation on node 102674. One arc is the continuation of a previous branch."
          },
          {
            "id": 83769,
            "message": "INFO: Bifurcation on node 103238. One arc is the continuation of a previous branch."
          },
          {
            "id": 83770,
            "message": "INFO: Bifurcation on node 103230. One arc is the continuation of a previous branch."
          },
          {
            "id": 83771,
            "message": "INFO: Bifurcation on node 33342. One arc is the continuation of a previous branch."
          },
          {
            "id": 83772,
            "message": "INFO: Bifurcation on node 33340. One arc is the continuation of a previous branch."
          },
          {
            "id": 83773,
            "message": "INFO: Bifurcation on node 33338. One arc is the continuation of a previous branch."
          },
          {
            "id": 83774,
            "message": "INFO: Bifurcation on node 33697. One arc is the continuation of a previous branch."
          },
          {
            "id": 83775,
            "message": "INFO: Bifurcation on node 32739. One arc is the continuation of a previous branch."
          },
          {
            "id": 83776,
            "message": "INFO: Bifurcation on node 33295. One arc is the continuation of a previous branch."
          },
          {
            "id": 83777,
            "message": "INFO: Bifurcation on node 33055. One arc is the continuation of a previous branch."
          },
          {
            "id": 83778,
            "message": "INFO: Bifurcation on node 33054. One arc is the continuation of a previous branch."
          },
          {
            "id": 83779,
            "message": "INFO: Bifurcation on node 102459. One arc is the continuation of a previous branch."
          },
          {
            "id": 83780,
            "message": "INFO: Bifurcation on node 32772. One arc is the continuation of a previous branch."
          },
          {
            "id": 83781,
            "message": "INFO: Bifurcation on node 32771. One arc is the continuation of a previous branch."
          },
          {
            "id": 83782,
            "message": "INFO: Bifurcation on node 32766. One arc is the continuation of a previous branch."
          },
          {
            "id": 83783,
            "message": "INFO: Bifurcation on node 32767. One arc is the continuation of a previous branch."
          },
          {
            "id": 83784,
            "message": "INFO: Bifurcation on node 10127. One arc is the continuation of a previous branch."
          },
          {
            "id": 83785,
            "message": "INFO: Bifurcation on node 10095. One arc is the continuation of a previous branch."
          },
          {
            "id": 83786,
            "message": "INFO: Bifurcation on node 10097. One arc is the continuation of a previous branch."
          },
          {
            "id": 83787,
            "message": "INFO: Bifurcation on node 10079. One arc is the continuation of a previous branch."
          },
          {
            "id": 83788,
            "message": "INFO: Bifurcation on node 32913. One arc is the continuation of a previous branch."
          },
          {
            "id": 83789,
            "message": "INFO: Bifurcation on node 32600. One arc is the continuation of a previous branch."
          },
          {
            "id": 83790,
            "message": "INFO: Bifurcation on node 102447. One arc is the continuation of a previous branch."
          },
          {
            "id": 83791,
            "message": "INFO: Bifurcation on node 102623. One arc is the continuation of a previous branch."
          },
          {
            "id": 83792,
            "message": "INFO: Bifurcation on node 102626. One arc is the continuation of a previous branch."
          },
          {
            "id": 83793,
            "message": "INFO: Bifurcation on node 32194. One arc is the continuation of a previous branch."
          },
          {
            "id": 83794,
            "message": "INFO: Bifurcation on node 102629. One arc is the continuation of a previous branch."
          },
          {
            "id": 83795,
            "message": "INFO: Bifurcation on node 32191. One arc is the continuation of a previous branch."
          },
          {
            "id": 83796,
            "message": "INFO: Bifurcation on node 27743. One arc is the continuation of a previous branch."
          },
          {
            "id": 83797,
            "message": "INFO: Bifurcation on node 102662. One arc is the continuation of a previous branch."
          },
          {
            "id": 83798,
            "message": "INFO: Bifurcation on node 33543. One arc is the continuation of a previous branch."
          },
          {
            "id": 83799,
            "message": "INFO: Bifurcation on node 32966. One arc is the continuation of a previous branch."
          },
          {
            "id": 83800,
            "message": "INFO: Bifurcation on node 1792. One arc is the continuation of a previous branch."
          },
          {
            "id": 83801,
            "message": "INFO: Bifurcation on node 14214. One arc is the continuation of a previous branch."
          },
          {
            "id": 83802,
            "message": "INFO: Bifurcation on node 32987. One arc is the continuation of a previous branch."
          },
          {
            "id": 83803,
            "message": "INFO: Bifurcation on node 32986. One arc is the continuation of a previous branch."
          },
          {
            "id": 83804,
            "message": "INFO: Bifurcation on node 32971. One arc is the continuation of a previous branch."
          },
          {
            "id": 83805,
            "message": "INFO: Bifurcation on node 33305. One arc is the continuation of a previous branch."
          },
          {
            "id": 83806,
            "message": "INFO: Bifurcation on node 14335. One arc is the continuation of a previous branch."
          },
          {
            "id": 83807,
            "message": "INFO: Bifurcation on node 32968. One arc is the continuation of a previous branch."
          },
          {
            "id": 83808,
            "message": "INFO: Bifurcation on node 32969. One arc is the continuation of a previous branch."
          },
          {
            "id": 83809,
            "message": "INFO: Bifurcation on node 32970. One arc is the continuation of a previous branch."
          },
          {
            "id": 83810,
            "message": "INFO: Bifurcation on node 33314. One arc is the continuation of a previous branch."
          },
          {
            "id": 83811,
            "message": "INFO: Bifurcation on node 33098. One arc is the continuation of a previous branch."
          },
          {
            "id": 83812,
            "message": "INFO: Bifurcation on node 103546. One arc is the continuation of a previous branch."
          },
          {
            "id": 83813,
            "message": "INFO: Bifurcation on node 103549. One arc is the continuation of a previous branch."
          },
          {
            "id": 83814,
            "message": "INFO: Bifurcation on node 33027. One arc is the continuation of a previous branch."
          },
          {
            "id": 83815,
            "message": "INFO: Bifurcation on node 33274. One arc is the continuation of a previous branch."
          },
          {
            "id": 83816,
            "message": "INFO: Bifurcation on node 102605. One arc is the continuation of a previous branch."
          },
          {
            "id": 83817,
            "message": "INFO: Bifurcation on node 14235. One arc is the continuation of a previous branch."
          },
          {
            "id": 83818,
            "message": "INFO: Bifurcation on node 33047. One arc is the continuation of a previous branch."
          },
          {
            "id": 83819,
            "message": "INFO: Bifurcation on node 33048. One arc is the continuation of a previous branch."
          },
          {
            "id": 83820,
            "message": "INFO: Bifurcation on node 27707. One arc is the continuation of a previous branch."
          },
          {
            "id": 83821,
            "message": "INFO: Bifurcation on node 32195. One arc is the continuation of a previous branch."
          },
          {
            "id": 83822,
            "message": "INFO: Bifurcation on node 27797. One arc is the continuation of a previous branch."
          },
          {
            "id": 83823,
            "message": "INFO: Bifurcation on node 27798. One arc is the continuation of a previous branch."
          },
          {
            "id": 83824,
            "message": "INFO: Bifurcation on node 102608. One arc is the continuation of a previous branch."
          },
          {
            "id": 83825,
            "message": "INFO: Bifurcation on node 101767. One arc is the continuation of a previous branch."
          },
          {
            "id": 83826,
            "message": "INFO: Bifurcation on node 101772. One arc is the continuation of a previous branch."
          },
          {
            "id": 83827,
            "message": "INFO: Bifurcation on node 32192. One arc is the continuation of a previous branch."
          },
          {
            "id": 83828,
            "message": "INFO: Bifurcation on node 14308. One arc is the continuation of a previous branch."
          },
          {
            "id": 83829,
            "message": "INFO: Bifurcation on node 14309. One arc is the continuation of a previous branch."
          },
          {
            "id": 83830,
            "message": "INFO: Bifurcation on node 33046. One arc is the continuation of a previous branch."
          },
          {
            "id": 83831,
            "message": "INFO: Bifurcation on node 14243. One arc is the continuation of a previous branch."
          },
          {
            "id": 83832,
            "message": "INFO: Bifurcation on node 33045. One arc is the continuation of a previous branch."
          },
          {
            "id": 83833,
            "message": "INFO: Bifurcation on node 14397. One arc is the continuation of a previous branch."
          },
          {
            "id": 83834,
            "message": "INFO: Bifurcation on node 102495. One arc is the continuation of a previous branch."
          },
          {
            "id": 83835,
            "message": "INFO: Bifurcation on node 102492. One arc is the continuation of a previous branch."
          },
          {
            "id": 83836,
            "message": "INFO: Bifurcation on node 102974. One arc is the continuation of a previous branch."
          },
          {
            "id": 83837,
            "message": "INFO: Bifurcation on node 102977. One arc is the continuation of a previous branch."
          },
          {
            "id": 83838,
            "message": "INFO: Bifurcation on node 32898. One arc is the continuation of a previous branch."
          },
          {
            "id": 83839,
            "message": "INFO: Bifurcation on node 26904. One arc is the continuation of a previous branch."
          },
          {
            "id": 83840,
            "message": "INFO: Bifurcation on node 27348. One arc is the continuation of a previous branch."
          },
          {
            "id": 83841,
            "message": "INFO: Bifurcation on node 26905. One arc is the continuation of a previous branch."
          },
          {
            "id": 83842,
            "message": "INFO: Bifurcation on node 32711. One arc is the continuation of a previous branch."
          },
          {
            "id": 83843,
            "message": "INFO: Bifurcation on node 32713. One arc is the continuation of a previous branch."
          },
          {
            "id": 83844,
            "message": "INFO: Bifurcation on node 32716. One arc is the continuation of a previous branch."
          },
          {
            "id": 83845,
            "message": "INFO: Bifurcation on node 32717. One arc is the continuation of a previous branch."
          },
          {
            "id": 83846,
            "message": "INFO: Bifurcation on node 32833. One arc is the continuation of a previous branch."
          },
          {
            "id": 83847,
            "message": "INFO: Bifurcation on node 32834. One arc is the continuation of a previous branch."
          },
          {
            "id": 83848,
            "message": "INFO: Bifurcation on node 33080. One arc is the continuation of a previous branch."
          },
          {
            "id": 83849,
            "message": "INFO: Bifurcation on node 102465. One arc is the continuation of a previous branch."
          },
          {
            "id": 83850,
            "message": "INFO: Bifurcation on node 33582. One arc is the continuation of a previous branch."
          },
          {
            "id": 83851,
            "message": "INFO: Bifurcation on node 32576. One arc is the continuation of a previous branch."
          },
          {
            "id": 83852,
            "message": "INFO: Bifurcation on node 32574. One arc is the continuation of a previous branch."
          },
          {
            "id": 83853,
            "message": "INFO: Bifurcation on node 32580. One arc is the continuation of a previous branch."
          },
          {
            "id": 83854,
            "message": "INFO: Bifurcation on node 32578. One arc is the continuation of a previous branch."
          },
          {
            "id": 83855,
            "message": "INFO: Bifurcation on node 32738. One arc is the continuation of a previous branch."
          },
          {
            "id": 83856,
            "message": "INFO: Bifurcation on node 102468. One arc is the continuation of a previous branch."
          },
          {
            "id": 83857,
            "message": "WARNING: LRS attributes on node features have been updated"
          }
        ]
      },
      "point": {
        "geometryType": "Point",
        "features": [
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                322122.885487853,
                4538380.19051569
              ]
            },
            "properties": {
              "id": 604942,
              "state": null,
              "expl_id": null,
              "node_id": "7323",
              "descript": {
                "value": "245.614",
                "header": "128"
              },
              "state_aux": null,
              "nodecat_id": "DIPÒSIT",
              "node_id_aux": null,
              "fprocesscat_id": 116,
              "nodecat_id_aux": null
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                321805.38916115,
                4537717.26168685
              ]
            },
            "properties": {
              "id": 605437,
              "state": null,
              "expl_id": null,
              "node_id": "27750",
              "descript": {
                "value": "336.879",
                "header": "27466"
              },
              "state_aux": null,
              "nodecat_id": "DIPÒSIT",
              "node_id_aux": null,
              "fprocesscat_id": 116,
              "nodecat_id_aux": null
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                303443.532816362,
                4519275.90008848
              ]
            },
            "properties": {
              "id": 605560,
              "state": null,
              "expl_id": null,
              "node_id": "6695",
              "descript": {
                "value": "15168.233",
                "header": "6693"
              },
              "state_aux": null,
              "nodecat_id": "DIPÒSIT",
              "node_id_aux": null,
              "fprocesscat_id": 116,
              "nodecat_id_aux": null
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                315618.718061247,
                4531033.4643299
              ]
            },
            "properties": {
              "id": 604937,
              "state": null,
              "expl_id": null,
              "node_id": "1984",
              "descript": {
                "value": "912.725",
                "header": "393"
              },
              "state_aux": null,
              "nodecat_id": "ARQ_DESG",
              "node_id_aux": null,
              "fprocesscat_id": 116,
              "nodecat_id_aux": null
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                294679.424164213,
                4513979.73305612
              ]
            },
            "properties": {
              "id": 605463,
              "state": null,
              "expl_id": null,
              "node_id": "4404",
              "descript": {
                "value": "3908.311",
                "header": "6693"
              },
              "state_aux": null,
              "nodecat_id": "ARQ_DESG",
              "node_id_aux": null,
              "fprocesscat_id": 116,
              "nodecat_id_aux": null
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                297662.915991688,
                4514444.9810756
              ]
            },
            "properties": {
              "id": 605501,
              "state": null,
              "expl_id": null,
              "node_id": "4439",
              "descript": {
                "value": "7268.508",
                "header": "6693"
              },
              "state_aux": null,
              "nodecat_id": "ARQ_DESG",
              "node_id_aux": null,
              "fprocesscat_id": 116,
              "nodecat_id_aux": null
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                308877.874561697,
                4523252.08475571
              ]
            },
            "properties": {
              "id": 605593,
              "state": null,
              "expl_id": null,
              "node_id": "14039",
              "descript": {
                "value": "8.372",
                "header": "1884"
              },
              "state_aux": null,
              "nodecat_id": "ARQ_DESG",
              "node_id_aux": null,
              "fprocesscat_id": 116,
              "nodecat_id_aux": null
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                363409.47318127,
                4556508.88952651
              ]
            },
            "properties": {
              "id": 604933,
              "state": null,
              "expl_id": null,
              "node_id": "14373",
              "descript": {
                "value": "1070.128",
                "header": "13846"
              },
              "state_aux": null,
              "nodecat_id": "ARQ_SECCIONAMENT",
              "node_id_aux": null,
              "fprocesscat_id": 116,
              "nodecat_id_aux": null
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                378952.49904,
                4565932.14617
              ]
            },
            "properties": {
              "id": 604948,
              "state": null,
              "expl_id": null,
              "node_id": "28282",
              "descript": {
                "value": "3014.404",
                "header": "11053"
              },
              "state_aux": null,
              "nodecat_id": "ARQ_SECCIONAMENT",
              "node_id_aux": null,
              "fprocesscat_id": 116,
              "nodecat_id_aux": null
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                378912.8557,
                4565953.0996
              ]
            },
            "properties": {
              "id": 604949,
              "state": null,
              "expl_id": null,
              "node_id": "28544",
              "descript": {
                "value": "3059.244",
                "header": "11053"
              },
              "state_aux": null,
              "nodecat_id": "ARQ_SECCIONAMENT",
              "node_id_aux": null,
              "fprocesscat_id": 116,
              "nodecat_id_aux": null
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                378816.673853,
                4566109.79126
              ]
            },
            "properties": {
              "id": 604950,
              "state": null,
              "expl_id": null,
              "node_id": "28283",
              "descript": {
                "value": "3278.487",
                "header": "11053"
              },
              "state_aux": null,
              "nodecat_id": "ARQ_SECCIONAMENT",
              "node_id_aux": null,
              "fprocesscat_id": 116,
              "nodecat_id_aux": null
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                378784.594220241,
                4566162.80444413
              ]
            },
            "properties": {
              "id": 604951,
              "state": null,
              "expl_id": null,
              "node_id": "28543",
              "descript": {
                "value": "3340.451",
                "header": "11053"
              },
              "state_aux": null,
              "nodecat_id": "ARQ_SECCIONAMENT",
              "node_id_aux": null,
              "fprocesscat_id": 116,
              "nodecat_id_aux": null
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                377264.807214156,
                4561573.69723663
              ]
            },
            "properties": {
              "id": 605019,
              "state": null,
              "expl_id": null,
              "node_id": "3182",
              "descript": {
                "value": "2096.782",
                "header": "7587"
              },
              "state_aux": null,
              "nodecat_id": "ARQ_SECCIONAMENT",
              "node_id_aux": null,
              "fprocesscat_id": 116,
              "nodecat_id_aux": null
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                381367.503752153,
                4561406.58264429
              ]
            },
            "properties": {
              "id": 605037,
              "state": null,
              "expl_id": null,
              "node_id": "27522",
              "descript": {
                "value": "1254.777",
                "header": "27521"
              },
              "state_aux": null,
              "nodecat_id": "ARQ_SECCIONAMENT",
              "node_id_aux": null,
              "fprocesscat_id": 116,
              "nodecat_id_aux": null
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                363525.431667711,
                4557333.67809996
              ]
            },
            "properties": {
              "id": 605156,
              "state": null,
              "expl_id": null,
              "node_id": "13846",
              "descript": {
                "value": "122.327",
                "header": "3705"
              },
              "state_aux": null,
              "nodecat_id": "ARQ_SECCIONAMENT",
              "node_id_aux": null,
              "fprocesscat_id": 116,
              "nodecat_id_aux": null
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                302096.184420575,
                4517711.59929515
              ]
            },
            "properties": {
              "id": 605248,
              "state": null,
              "expl_id": null,
              "node_id": "10140",
              "descript": {
                "value": "2400.702",
                "header": "4951"
              },
              "state_aux": null,
              "nodecat_id": "ARQ_SECCIONAMENT",
              "node_id_aux": null,
              "fprocesscat_id": 116,
              "nodecat_id_aux": null
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                340361.891784347,
                4560428.90825113
              ]
            },
            "properties": {
              "id": 605275,
              "state": null,
              "expl_id": null,
              "node_id": "27524",
              "descript": {
                "value": "1893.179",
                "header": "9552"
              },
              "state_aux": null,
              "nodecat_id": "ARQ_SECCIONAMENT",
              "node_id_aux": null,
              "fprocesscat_id": 116,
              "nodecat_id_aux": null
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                344945.298919478,
                4565228.97603001
              ]
            },
            "properties": {
              "id": 605305,
              "state": null,
              "expl_id": null,
              "node_id": "26931",
              "descript": {
                "value": "3255.914",
                "header": "2310"
              },
              "state_aux": null,
              "nodecat_id": "ARQ_SECCIONAMENT",
              "node_id_aux": null,
              "fprocesscat_id": 116,
              "nodecat_id_aux": null
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                340264.6208,
                4560770.4248
              ]
            },
            "properties": {
              "id": 605396,
              "state": null,
              "expl_id": null,
              "node_id": "2332",
              "descript": {
                "value": "3.901",
                "header": "2333"
              },
              "state_aux": null,
              "nodecat_id": "ARQ_SECCIONAMENT",
              "node_id_aux": null,
              "fprocesscat_id": 116,
              "nodecat_id_aux": null
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                380662.797297744,
                4571177.70919118
              ]
            },
            "properties": {
              "id": 605413,
              "state": null,
              "expl_id": null,
              "node_id": "28336",
              "descript": {
                "value": "2783.254",
                "header": "11924"
              },
              "state_aux": null,
              "nodecat_id": "ARQ_SECCIONAMENT",
              "node_id_aux": null,
              "fprocesscat_id": 116,
              "nodecat_id_aux": null
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                379398.9213,
                4562572.6897
              ]
            },
            "properties": {
              "id": 605427,
              "state": null,
              "expl_id": null,
              "node_id": "26929",
              "descript": {
                "value": "148.300",
                "header": "9822"
              },
              "state_aux": null,
              "nodecat_id": "ARQ_SECCIONAMENT",
              "node_id_aux": null,
              "fprocesscat_id": 116,
              "nodecat_id_aux": null
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                292028.77620507,
                4516057.92026936
              ]
            },
            "properties": {
              "id": 605454,
              "state": null,
              "expl_id": null,
              "node_id": "103222",
              "descript": {
                "value": "7.541",
                "header": "6693"
              },
              "state_aux": null,
              "nodecat_id": "ARQ_SECCIONAMENT",
              "node_id_aux": null,
              "fprocesscat_id": 116,
              "nodecat_id_aux": null
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                295531.482068,
                4514196.97765
              ]
            },
            "properties": {
              "id": 605468,
              "state": null,
              "expl_id": null,
              "node_id": "4089",
              "descript": {
                "value": "4858.276",
                "header": "6693"
              },
              "state_aux": null,
              "nodecat_id": "ARQ_SECCIONAMENT",
              "node_id_aux": null,
              "fprocesscat_id": 116,
              "nodecat_id_aux": null
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                300255.533636509,
                4515963.4502847
              ]
            },
            "properties": {
              "id": 605513,
              "state": null,
              "expl_id": null,
              "node_id": "4591",
              "descript": {
                "value": "10380.835",
                "header": "6693"
              },
              "state_aux": null,
              "nodecat_id": "ARQ_SECCIONAMENT",
              "node_id_aux": null,
              "fprocesscat_id": 116,
              "nodecat_id_aux": null
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                337422.238917701,
                4554363.46110861
              ]
            },
            "properties": {
              "id": 605680,
              "state": null,
              "expl_id": null,
              "node_id": "1847",
              "descript": {
                "value": "2041.843",
                "header": "2100"
              },
              "state_aux": null,
              "nodecat_id": "ARQ_SECCIONAMENT",
              "node_id_aux": null,
              "fprocesscat_id": 116,
              "nodecat_id_aux": null
            }
          },
          {
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [
                380554.834535885,
                4562198.6757514
              ]
            },
            "properties": {
              "id": 605719,
              "state": null,
              "expl_id": null,
              "node_id": "27521",
              "descript": {
                "value": "0",
                "header": "27521"
              },
              "state_aux": null,
              "nodecat_id": "ARQ_SECCIONAMENT",
              "node_id_aux": null,
              "fprocesscat_id": 116,
              "nodecat_id_aux": null
            }
          }
        ]
      },
      "line": {},
      "polygon": {}
    }
  }
}
```