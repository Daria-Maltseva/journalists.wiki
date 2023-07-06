# Network analysis 
## Topics networks 
### 2-mode topics network 
* jour1.net (topics)       
```
2-Mode Network.
Number of vertices (n): 148498
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                271073              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=148474, Cols=24
Density [2-Mode] = 0.07607196
Average Degree = 3.65086398`
```
Indegree -- degrees for topics. Most popular topics are GOVERNMENT_LEGISLATURES, HEALTH, and ECONOMY. 
```
1. Input Degree of N1 (148498)
==============================================================================
Dimension: 148498
The lowest value:                         0.0000
The highest value:                    43743.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1    148475                  43743.0000   GOVERNMENT_LEGISLATURES
         2    148487                  39171.0000   HEALTH
         3    148480                  24747.0000   ECONOMY
         4    148493                  18603.0000   SPORT
         5    148477                  17647.0000   POLICE_CRIME
         6    148476                  13189.0000   CAMPAIGNS_ELECTIONS
         7    148497                  13069.0000   ENTERTAINMENT_CELEBRITY
         8    148491                  11596.0000   SOCIAL_ISSUES
         9    148495                  10148.0000   LIFESTYLE
        10    148478                   8602.0000   COURT
        11    148496                   8522.0000   CULTURE
        12    148498                   6248.0000   OTHER
        13    148494                   5782.0000   SCIENCE_TECHNOLOGY
        14    148486                   5748.0000   ACCIDENTS
        15    148484                   5687.0000   TRANSPORTATION
        16    148479                   5591.0000   DEFENSE_SECURITY
        17    148489                   5487.0000   LABOR_EMPLOYEMENT
        18    148481                   5111.0000   EDUCATION
        19    148490                   4996.0000   PROTEST
        20    148492                   4776.0000   MEDIA
        21    148482                   4669.0000   ENVIRONMENT
        22    148485                   3542.0000   HOUSING
        23    148488                   2272.0000   RELIGION
        24    148483                   2127.0000   ENERGY
--------------------------------------------------------
Sum (all values):                    271073.0000
```
### 1-mode topics network 
`TT.net`
Arcs to Edges, Deleted loops 
```
5. Deleted loops in N4 (24)
==============================================================================
Number of vertices (n): 24
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              1
Number of lines with value#1              0            275
----------------------------------------------------------
Total number of lines                     0            276
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.95833333
Density2 [no loops allowed] = 1.00000000
Average Degree = 23.00000000
```
We get a clique, where all the nodes are connected to each other.     
Count **weighted degree**
```
      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1         1                  58125.0000   GOVERNMENT_LEGISLATURES
         2        13                  41983.0000   HEALTH
         3         6                  29658.0000   ECONOMY
         4         3                  18529.0000   POLICE_CRIME
         5        17                  16776.0000   SOCIAL_ISSUES
         6         2                  13899.0000   CAMPAIGNS_ELECTIONS
         7        23                  12727.0000   ENTERTAINMENT_CELEBRITY
         8        21                  12317.0000   LIFESTYLE
         9         4                  11360.0000   COURT
        10        19                   9592.0000   SPORT
--------------------------------------------------------
```
**Remove lines with value lower than**... 
```
6. Sorted lines [Asc Val] in N5 (24)
==============================================================================
Lowest value of line:               1.00000000
Highest value of line:          13462.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                1.0000]            1      0.3623            1    0.3623
 (                1.0000 ...              709.4737]          219     79.3478          220   79.7101
 (              709.4737 ...             1417.9474]           29     10.5072          249   90.2174
 (             1417.9474 ...             2126.4210]           13      4.7101          262   94.9275
 (             2126.4210 ...             2834.8947]            7      2.5362          269   97.4638
 (             2834.8947 ...             3543.3684]            2      0.7246          271   98.1884
 (             3543.3684 ...             4251.8421]            1      0.3623          272   98.5507
 (             4251.8421 ...             4960.3158]            1      0.3623          273   98.9130
 (             4960.3158 ...             5668.7895]            1      0.3623          274   99.2754
 (             5668.7895 ...             6377.2632]            0      0.0000          274   99.2754
 (             6377.2632 ...             7085.7368]            0      0.0000          274   99.2754
 (             7085.7368 ...             7794.2105]            0      0.0000          274   99.2754
 (             7794.2105 ...             8502.6842]            0      0.0000          274   99.2754
 (             8502.6842 ...             9211.1579]            1      0.3623          275   99.6377
 (             9211.1579 ...             9919.6316]            0      0.0000          275   99.6377
 (             9919.6316 ...            10628.1053]            0      0.0000          275   99.6377
 (            10628.1053 ...            11336.5790]            0      0.0000          275   99.6377
 (            11336.5790 ...            12045.0526]            0      0.0000          275   99.6377
 (            12045.0526 ...            12753.5263]            0      0.0000          275   99.6377
 (            12753.5263 ...            13462.0000]            1      0.3623          276  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                      276    100.0000
```

Threshold 700:        
![image](https://github.com/Daria-Maltseva/journalists/assets/40298662/caa86987-8a5b-4917-81e0-84df92975b44)
Threshold 1000:  
![image](https://github.com/Daria-Maltseva/journalists/assets/40298662/ac28c910-6bda-4d7f-8031-9d53483a416a)
Threshold 1400:  
![image](https://github.com/Daria-Maltseva/journalists/assets/40298662/b22b67eb-ab55-4816-812d-78d5bf1bc1b9)

These are just screen-shots, we have good SVG pictures in the folder. For all pictures, line values are normalized according to Max value. All the nodes are preserved, becoming isolates.  

### Blockmodeling 
d5 dissimilarity - dendrogram: 
![image](https://github.com/Daria-Maltseva/journalists/assets/40298662/461a9b54-0a80-420e-b3c9-8996a850bbe8)         
We choose to have 4 clusters, close them in Hierarchy       
Hierarchy - Make Partition    
Choose original network (N6), partition, Hierarchical Clustering Permutation [Ward] - > Export as Matrix to EPS> Using Permutation + Partition.     
Matrix with non-normalized values of lines: 
![image](https://github.com/Daria-Maltseva/journalists/assets/40298662/c56ebe93-d0a0-46d6-8356-3ab8517e21b4)

Matrix with normalized values of lines (by thresholds 300, 700, 1000). 
```
6. Sorted lines [Asc Val] in N5 (24)
==============================================================================
Lowest value of line:               1.00000000
Highest value of line:          13462.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...              300.0000]          163     59.0580          163   59.0580
 (              300.0000 ...              700.0000]           57     20.6522          220   79.7101
 (              700.0000 ...             1000.0000]           15      5.4348          235   85.1449
 (             1000.0000 ...            13462.0000]           41     14.8551          276  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                      276    100.0000
```
 
![image](https://github.com/Daria-Maltseva/journalists/assets/40298662/76440fb9-b4c4-40c9-844e-dbaebc438af2)
   
## Sources networks 
### 2-mode network 
Info    
```
2-Mode Network.
Number of vertices (n): 148493
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                410348              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=148474, Cols=19
Density [2-Mode] = 0.14546158
Average Degree = 5.52683291
```
Indegree -- degrees for sources. Most popular soucres are 
```
8. Input Degree of N30 (148493)
==============================================================================
Dimension: 148493
The lowest value:                         0.0000
The highest value:                    88381.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1    148491                  88381.0000   	DIVERSITYPOINTSOFVIEW	* 
         2    148490                  70925.0000   	DIVERSITYTYPE	* 
         3    148475                  57783.0000   	STATEPOLPARTY	
         4    148485                  23889.0000   	MEDIA	
         5    148484                  23886.0000   	CITIZEN	
         6    148492                  23289.0000   	EXPERTUSE	* 
         7    148476                  20460.0000   	BUSINESSCOMPANY	
         8    148480                  13228.0000   	HEALTH	
         9    148486                  11920.0000   	SPORTS	
        10    148482                  11258.0000   	CIVILSOCIETY	
        11    148487                  11013.0000   	CELEBERITY	
        12    148481                  10674.0000   	EDUCATIONAL	
        13    148493                  10580.0000   	WITNESS	* 
        14    148477                   8537.0000   	POLICESECURITY	
        15    148478                   8334.0000   	LEGALCOURT	
        16    148488                   7995.0000   	ANONYMOUS	
        17    148489                   4127.0000   	OTHER	
        18    148479                   2340.0000   	MILITARYDEFENSE	
        19    148483                   1729.0000   	RELIGIONCHURCH	
--------------------------------------------------------
Sum (all values):                    410348.0000
```
Though, we have to remove some indicators, as they are not fully correspond to the idea of media "source". 
These would be: 
* DIVERSITYPOINTSOFVIEW
* DIVERSITYTYPE
* EXPERTSOURCEUSE
* WITNESSSOURCE      
We will remove them on the next stage.       

### 1-mode network 
SS.net.      
Arcs to Edges, Deleted loops
Delete extra indicators     
Info on network: 
```
34. Bidirected Arcs to Edges (MAX) of N33 (19)
==============================================================================
Number of vertices (n): 19
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              0
Number of lines with value#1              0            171
----------------------------------------------------------
Total number of lines                     0            171
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.94736842
Density2 [no loops allowed] = 1.00000000
Average Degree = 18.00000000
```
We remove extra indicators:    
* DIVERSITYPOINTSOFVIEW 17      
* DIVERSITYTYPE 16     
* EXPERTSOURCEUSE 18     
* WITNESSSOURCE  19          

Count **weighted degree**:       
```
9. Weighted Input Degree of N35 (15)
==============================================================================
Dimension: 15
The lowest value:                      2697.0000
The highest value:                    57458.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1         1                  57458.0000   	STATEPOLPARTY	
         2        10                  38202.0000   	CITIZEN	
         3        11                  32640.0000   	MEDIA	
         4         2                  24168.0000   	BUSINESSCOMPANY	
         5         8                  20225.0000   	CIVILSOCIETY	
         6         6                  18031.0000   	HEALTH	
         7         7                  17441.0000   	EDUCATIONAL	
         8        14                  15015.0000   	ANONYMOUS	
         9         4                  12827.0000   	LEGALCOURT	
        10         3                  12027.0000   	POLICESECURITY	
--------------------------------------------------------
Sum (all values):                    274540.0000
```
Use this info in visualization:           
![image](https://github.com/Daria-Maltseva/journalists/assets/40298662/9966f4de-e75e-4702-ac83-d6801b6c1701)

**Remove lines with value lower than...**
```
35. Removing vertices [16-19] from N34 (15)
==============================================================================
Lowest value of line:              23.00000000
Highest value of line:           9564.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...               23.0000]            1      0.9524            1    0.9524
 (               23.0000 ...              525.1579]           48     45.7143           49   46.6667
 (              525.1579 ...             1027.3158]           19     18.0952           68   64.7619
 (             1027.3158 ...             1529.4737]            8      7.6190           76   72.3810
 (             1529.4737 ...             2031.6316]            9      8.5714           85   80.9524
 (             2031.6316 ...             2533.7895]            6      5.7143           91   86.6667
 (             2533.7895 ...             3035.9474]            3      2.8571           94   89.5238
 (             3035.9474 ...             3538.1053]            1      0.9524           95   90.4762
 (             3538.1053 ...             4040.2632]            1      0.9524           96   91.4286
 (             4040.2632 ...             4542.4211]            3      2.8571           99   94.2857
 (             4542.4211 ...             5044.5790]            1      0.9524          100   95.2381
 (             5044.5790 ...             5546.7368]            1      0.9524          101   96.1905
 (             5546.7368 ...             6048.8947]            0      0.0000          101   96.1905
 (             6048.8947 ...             6551.0526]            1      0.9524          102   97.1429
 (             6551.0526 ...             7053.2105]            0      0.0000          102   97.1429
 (             7053.2105 ...             7555.3684]            1      0.9524          103   98.0952
 (             7555.3684 ...             8057.5263]            0      0.0000          103   98.0952
 (             8057.5263 ...             8559.6842]            0      0.0000          103   98.0952
 (             8559.6842 ...             9061.8421]            0      0.0000          103   98.0952
 (             9061.8421 ...             9564.0000]            2      1.9048          105  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                      105    100.0000
```
Threshold 300: didn't work well, just some lines were removed. 
Threshold 500: 
![image](https://github.com/Daria-Maltseva/journalists/assets/40298662/7499e178-cdf0-411f-9328-c30083824b37)
Threshold 700: pretty the same picture (in folder) 
Threshold 1200: 
![image](https://github.com/Daria-Maltseva/journalists/assets/40298662/a5134729-b8e9-4ba5-80d8-355d6b27dc49)
For all pictures, line values are normalized according to Max value. All the nodes are preserved, becoming isolates.      

### Blockmodeling 
d5 dissimilarity      
dendrogram      
![image](https://github.com/Daria-Maltseva/journalists/assets/40298662/c15870bd-a9ec-4111-95c7-3289d6c64df3)
We choose to have 4 clusters, close them in Hierarchy
Hierarchy - Make Partition.       
We can make a picture with the obtained clusters.      
![image](https://github.com/Daria-Maltseva/journalists/assets/40298662/c94c1279-6461-4e3d-a53c-724720219370)

Choose original network, partition, Hierarchical Clustering Permutation [Ward] - > Export as Matrix to EPS> Using Permutation + Partition.

![image](https://github.com/Daria-Maltseva/journalists/assets/40298662/1e08bb32-a6df-447b-803a-bdf540ea2c6f)
We will not normalize this matrix as it already looks good. But we moved the cluster of 5 nodes:     
![image](https://github.com/Daria-Maltseva/journalists/assets/40298662/11814cf2-816d-44e8-a1a3-91910f85afbe)

## Roles network 

### Network of roles and indicators 
For each indicator, we added the original role, to which it belongs. This would be a 2-mode network `Roles4.net`: 
```
Info on 2-Mode Network 2. C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\ANR-Lab General\Projects\Журналисты\Networks\Roles4.net [2-Mode] (73)
==============================================================================
2-Mode Network.
Number of vertices (n): 73
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                     0             67
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=6, Cols=67
Density [2-Mode] = 0.16666667
Average Degree = 1.83561644
```
The number of indicators for each role is the following:
```
2. Weak Components of N2 [>=2] (73, comp.=6)
==============================================================================
Dimension: 73
The lowest value:  1
The highest value: 6

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1         6    8.2192         6    8.2192 INTERVENTIONIST
         2        31   42.4658        37   50.6849 WATCHDOG
         3        11   15.0685        48   65.7534 LOYAL-FACILITATOR
         4         8   10.9589        56   76.7123 SERVICE
         5         6    8.2192        62   84.9315 INFOTAINMENT
         6        11   15.0685        73  100.0000 CIVIC
 ----------------------------------------------------------------
       Sum        73  100.0000
```
This pic can be shown as the model of research: 
![image](https://github.com/Daria-Maltseva/journalists/assets/40298662/d8431e3e-fed8-42fb-9e1a-74734f72e269)    

We can use the information on roles also to create partition - file `Roles4.clu`. 

### 2-mode network  
* jour3.net (roles)    
```
Info on 2-Mode Network 3. C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\ANR-Lab General\Projects\Журналисты\Networks\jour3_new.net [2-Mode] (148541)
==============================================================================
2-Mode Network.
Number of vertices (n): 148541
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                573675              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=148474, Cols=67
Density [2-Mode] = 0.05766877
Average Degree = 7.72413004
```  
Indegree -- Highest values: 
```
1. Input Degree of N3 (148541)
==============================================================================
Dimension: 148541
The lowest value:                         0.0000
The highest value:                    50297.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1    148478                  50297.0000   QUALIFYINGADJECTIVES
         2    148476                  42687.0000   INTERPRETATION
         3    148527                  26850.0000   PERSONALIZATION
         4    148492                  25868.0000   CRICTICISMOTHER
         5    148475                  24302.0000   JOURNALISTPOINTOFVIEW
         6    148493                  23330.0000   CRICTICISMOTHER_A
         7    148530                  21853.0000   EMOTIONS
         8    148529                  19274.0000   SENSATIONALISM
         9    148480                  17113.0000   INFOJUDICIALPROCESS
        10    148520                  16387.0000   IMPACTONEVERYDAYLIFE
        11    148535                  15203.0000   LOCALIMPACT
        12    148523                  13347.0000   CONSUMERINFORMATION
        13    148538                  13248.0000   CONTEXTUALBACKGROUNDINFO
        14    148536                  12724.0000   SOCIALCOMMUNITYIMPACT
        15    148532                  12623.0000   CITIZENREACTIONS
        16    148486                  11939.0000   DOUBTINGOTHER
        17    148528                  11802.0000   PRIVATELIFE
        18    148514                  11331.0000   POSITIVEIMAGE_REC
        19    148513                  11331.0000   POSITIVEIMAGE
        20    148481                  11075.0000   INFOJUDICIALPROCESS_A
        21    148487                  10675.0000   DOUBTINGOTHER_A
```      
### 1-mode network 
* RR.net  
Removed loops, arcs to edges 
```
7. Bidirected Arcs to Edges (MAX) of N6 (67)
==============================================================================
Number of vertices (n): 67
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              7
Number of lines with value#1              0           2188
----------------------------------------------------------
Total number of lines                     0           2195
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.97794609
Density2 [no loops allowed] = 0.99276346
Average Degree = 65.52238806
```
If we visualize the resulted network, we have a tightly connected tangle, which looks like this: 
![image](https://github.com/Daria-Maltseva/journalists/assets/40298662/77b80801-9c63-4c2f-a3d2-54503117bfdf)

We will need to **remove some links** according to the distribution of line values:  
```
==============================================================================
7. Bidirected Arcs to Edges (MAX) of N6 (67)
==============================================================================
Lowest value of line:               1.00000000
Highest value of line:          23458.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                1.0000]            7      0.3189            7    0.3189
 (                1.0000 ...              809.8621]         1623     73.9408         1630   74.2597
 (              809.8621 ...             1618.7241]          250     11.3895         1880   85.6492
 (             1618.7241 ...             2427.5862]          116      5.2847         1996   90.9339
 (             2427.5862 ...             3236.4483]           71      3.2346         2067   94.1686
 (             3236.4483 ...             4045.3103]           39      1.7768         2106   95.9453
 (             4045.3103 ...             4854.1724]           24      1.0934         2130   97.0387
 (             4854.1724 ...             5663.0345]           22      1.0023         2152   98.0410
 (             5663.0345 ...             6471.8966]           16      0.7289         2168   98.7699
 (             6471.8966 ...             7280.7586]            6      0.2733         2174   99.0433
 (             7280.7586 ...             8089.6207]            3      0.1367         2177   99.1800
 (             8089.6207 ...             8898.4828]            2      0.0911         2179   99.2711
 (             8898.4828 ...             9707.3448]            3      0.1367         2182   99.4077
 (             9707.3448 ...            10516.2069]            3      0.1367         2185   99.5444
 (            10516.2069 ...            11325.0690]            3      0.1367         2188   99.6811
 (            11325.0690 ...            12133.9310]            1      0.0456         2189   99.7267
 (            12133.9310 ...            12942.7931]            1      0.0456         2190   99.7722
 (            12942.7931 ...            13751.6552]            2      0.0911         2192   99.8633
 (            13751.6552 ...            14560.5172]            0      0.0000         2192   99.8633
 (            14560.5172 ...            15369.3793]            0      0.0000         2192   99.8633
 (            15369.3793 ...            16178.2414]            0      0.0000         2192   99.8633
 (            16178.2414 ...            16987.1035]            0      0.0000         2192   99.8633
 (            16987.1035 ...            17795.9655]            1      0.0456         2193   99.9089
 (            17795.9655 ...            18604.8276]            0      0.0000         2193   99.9089
 (            18604.8276 ...            19413.6897]            0      0.0000         2193   99.9089
 (            19413.6897 ...            20222.5517]            0      0.0000         2193   99.9089
 (            20222.5517 ...            21031.4138]            0      0.0000         2193   99.9089
 (            21031.4138 ...            21840.2759]            0      0.0000         2193   99.9089
 (            21840.2759 ...            22649.1379]            0      0.0000         2193   99.9089
 (            22649.1379 ...            23458.0000]            2      0.0911         2195  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                     2195    100.0000
```
Threshold 1000, vertices are colored according to partition (roles):     
![image](https://github.com/Daria-Maltseva/journalists/assets/40298662/43373b20-4e57-4cf3-aabb-d852e1c88739)
Threshold 1500, counted weighted degree, partition according to roles: 
![image](https://github.com/Daria-Maltseva/journalists/assets/40298662/29a1f32b-2d3d-4716-8183-240d3f3b56bc)

**Shrink network:**      
![image](https://github.com/Daria-Maltseva/journalists/assets/40298662/91de4dc4-2946-4af7-a242-29599ac356c2)
Or better this way, with the nodes describing the clusters preserve at the same places: 
![image](https://github.com/Daria-Maltseva/journalists/assets/40298662/317a7b96-b429-4e10-b568-79dafce965ff)


### Blockmodeling 
**Simple matrix visualization:**        
Network     
Partition    
Partition - Make permutation     
Save as matrix 
![image](https://github.com/Daria-Maltseva/journalists/assets/40298662/b50e09a9-46ad-4e3f-bcfe-ecdc1304fb3d)

**Indirect approach**: 
dendro: 
![image](https://github.com/Daria-Maltseva/journalists/assets/40298662/52a45f03-6ec1-44ac-88e0-5bd3478d3d77)
Hierarchy> Make Partition     
Partition - info       
```
==============================================================================
5. From Hierarchy H1 (67)
==============================================================================
Dimension: 67
The lowest value:  1
The highest value: 3

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1         8   11.9403         8   11.9403 JOURNALISTPOINTOFVIEW
         2        27   40.2985        35   52.2388 CALLTOACTION
         3        32   47.7612        67  100.0000 FIRSTPERSON
 ----------------------------------------------------------------
       Sum        67  100.0000
```
![image](https://github.com/Daria-Maltseva/journalists/assets/40298662/bb5e81c0-ac5c-4f75-9cd3-481112b8bb0c)
(exchanged places of clusters 2 and 3)               
We created the same matrix where the labels of nodes are marked according to partition according to roles. 
![image](https://github.com/Daria-Maltseva/journalists/assets/40298662/6a33a22f-a426-4a9c-a35d-8e394a381400)

 