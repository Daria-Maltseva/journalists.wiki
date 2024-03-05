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