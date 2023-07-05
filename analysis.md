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
   
## Sources network 

* jour2.net (sources)    
* SS.net 

## Roles network 

* jour3.net (roles)        
* RR.net  