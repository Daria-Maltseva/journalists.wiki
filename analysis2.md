# Network analysis 
General comment of Anuska: 
```
An idea is about the representation of the blockmodeling. It looks like the values on the edges are very skewed. Therefore I suggest recoding the values only for the graphical presentation into four categories where the last category will be a wider interval. In this way, you would see also smaller values on the edges.
You graphically presented 6 clusters obtained by the presented graph, not by the blockmodeling result. Have you tried to blockmodel into 6 clusters?
```
It means that we should      
* recode values into 4 groups to better represent the categories     
* try to blockmodel a model with 6 clusters 

We take files from `ANR-Lab General\Projects\Журналисты\Networks\Networks 2\1-mode`

## Print media 
### Preparation 
```
==============================================================================
1. C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\ANR-Lab General\Projects\Журналисты\Networks\Networks 2\1-mode\1-mode_Media sources\1-mode_Media sources\01_print.net (44)
==============================================================================
Number of vertices (n): 44
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              6              0
Number of lines with value#1           1928              0
----------------------------------------------------------
Total number of lines                  1934              0
----------------------------------------------------------
Number of loops                          44              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.99896694
Average Degree = 87.90909091
```
Get loops -- the number of observations each indicator was mentioned in: 
```
==============================================================================
5. Loops from N1 (44)
==============================================================================
Dimension: 44
The lowest value:                       290.0000
The highest value:                    17756.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1         4                  17756.0000   V018d.QUALIFYINGADJECTIVES
         2         2                  15206.0000   V018b.INTERPRETATION
         3        30                   8951.0000   V022a.PERSONALIZATION
         4        10                   8497.0000   V019e.CRICTICISMOTHER
         5         1                   7316.0000   V018a.JOURNALISTPOINTOFVIEW
         6        33                   6240.0000   V022d.EMOTIONS
         7         6                   5445.0000   V019a.INFOJUDICIALPROCESS
         8        32                   5266.0000   V022c.SENSATIONALISM
         9        24                   4619.0000   V021a.IMPACTONEVERYDAYLIFE
        10        39                   4548.0000   V023e.SOCIALCOMMUNITYIMPACT
        11        27                   4543.0000   V021d.CONSUMERINFORMATION
        12        18                   4444.0000   V010c.POSITIVEIMAGE
        13        38                   4372.0000   V023d.LOCALIMPACT
        14        31                   4108.0000   V022b.PRIVATELIFE
        15        41                   4054.0000   V023g.CONTEXTUALBACKGROUNDINFO
        16         8                   3968.0000   V019c.DOUBTINGOTHER
        17        35                   3663.0000   V023a.CITIZENREACTIONS
        18        12                   2544.0000   V019g.UNCOVERINGOTHER
        19        13                   2496.0000   V019h.EXTERNALINVESTIGATION
        20         7                   2226.0000   V019b.DOUBTINGJOURNALIST
        21        16                   2222.0000   V010a.DEFENSEACTIVITIES
        22        36                   2211.0000   V023b.CITIZENDEMAND
        23         5                   2177.0000   V018e.FIRSTPERSON
        24         9                   1958.0000   V019d.CRITICISMJOURNALIST
        25        43                   1814.0000   V023i.INFOCITIZENACTIVITIES
        26        19                   1812.0000   V010d.PROGRESSSUCESS
        27        26                   1742.0000   V021c.TIPSANDADVICE2
        28        28                   1703.0000   V021e.CONSUMERADVICE
        29        22                   1597.0000   V010g.PROMOTIONOFTHECOUNTRY
        30        34                   1507.0000   V022e.MORBIDITY
        31        40                   1428.0000   V023f.EDUCATINGONDUTIESANDRIGHTS
        32        37                   1270.0000   V023c.CREDIBILITYOFCITIZENS
        33        17                   1162.0000   V010b.DEFENSEPOLICIES
        34        21                   1073.0000   V010f.NATIONALTRIUMPHS
        35        25                   1045.0000   V021b.TIPSANDADVICE1
        36         3                   1033.0000   V018c.CALLTOACTION
        37        11                    960.0000   V019f.UNCOVERINGJOURNALIST
        38        20                    751.0000   V010e.COMPARISONTOOTHERCOUNTRIES
        39        14                    506.0000   V019i.INVESTIGATIVEREPORTING
        40        42                    475.0000   V023h.CITIZENQUESTIONS
        41        44                    436.0000   V023j.SUPPORTOFCITIZENMOVEMENTS
        42        23                    411.0000   V010h.PATRIOTISM
        43        29                    316.0000   V021f.PERSONALASSISTANCE
        44        15                    290.0000   V019j.CONFLICT
--------------------------------------------------------
Sum (all values):                    150161.0000
``` 
Remove loops     
Arcs to edges [MAX] or [MIN] (in this case, they are equivalent)     
Line values     
```
4. Bidirected Arcs to Edges (MAX) of N2 (44)
==============================================================================
Lowest value of line:               1.00000000
Highest value of line:           8685.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                1.0000]            3      0.3175            3    0.3175
 (                1.0000 ...              965.8889]          855     90.4762          858   90.7937
 (              965.8889 ...             1930.7778]           65      6.8783          923   97.6720
 (             1930.7778 ...             2895.6667]           11      1.1640          934   98.8360
 (             2895.6667 ...             3860.5556]            7      0.7407          941   99.5767
 (             3860.5556 ...             4825.4444]            2      0.2116          943   99.7884
 (             4825.4444 ...             5790.3333]            1      0.1058          944   99.8942
 (             5790.3333 ...             6755.2222]            0      0.0000          944   99.8942
 (             6755.2222 ...             7720.1111]            0      0.0000          944   99.8942
 (             7720.1111 ...             8685.0000]            1      0.1058          945  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                      945    100.0000
```
Normalize by Max 
```
==============================================================================
6. Normalize line values of N4 according to their Max (44)
==============================================================================
Lowest value of line:               0.00011514
Highest value of line:              1.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                0.0001]            3      0.3175            3    0.3175
 (                0.0001 ...                0.1112]          855     90.4762          858   90.7937
 (                0.1112 ...                0.2223]           65      6.8783          923   97.6720
 (                0.2223 ...                0.3334]           11      1.1640          934   98.8360
 (                0.3334 ...                0.4445]            7      0.7407          941   99.5767
 (                0.4445 ...                0.5556]            2      0.2116          943   99.7884
 (                0.5556 ...                0.6667]            1      0.1058          944   99.8942
 (                0.6667 ...                0.7778]            0      0.0000          944   99.8942
 (                0.7778 ...                0.8889]            0      0.0000          944   99.8942
 (                0.8889 ...                1.0000]            1      0.1058          945  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                      945    100.0000
```
Then we should remove some lines with low values. By trying different thresholds, I decided to choose 0.05 (5% of links).      
Remove -- Lines with value -- Lower than 0.05   
```
7. Removed lines with values lower than 0.0500 in N6 (44)
==============================================================================
Lowest value of line:               0.05031664
Highest value of line:              1.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                0.0503]            2      0.8850            2    0.8850
 (                0.0503 ...                0.1558]          168     74.3363          170   75.2212
 (                0.1558 ...                0.2614]           40     17.6991          210   92.9204
 (                0.2614 ...                0.3669]            8      3.5398          218   96.4602
 (                0.3669 ...                0.4724]            4      1.7699          222   98.2301
 (                0.4724 ...                0.5779]            2      0.8850          224   99.1150
 (                0.5779 ...                0.6834]            1      0.4425          225   99.5575
 (                0.6834 ...                0.7890]            0      0.0000          225   99.5575
 (                0.7890 ...                0.8945]            0      0.0000          225   99.5575
 (                0.8945 ...                1.0000]            1      0.4425          226  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                      226    100.0000
```
This network we use for blockmodeling. 

### Blockmodeling indirect      
We use indirect approach.    
```
Cluster -- Create complete cluster 
Operations -- Network + Cluster - Dissimilarity -- Network Based -- d5 - Corrected Euclidean-like dissimilarity
 / d6 - Corrected Manhattan-like dissimilarity     
```   
We choose this dissimilarity as it considers also the values of lines.    
Dendrograms are created:     
d5    
![image](https://github.com/user-attachments/assets/ccbe44d6-4ebb-45c3-8901-278c7851c36f)

d6    
![image](https://github.com/user-attachments/assets/46a110e8-018e-44ef-afab-68cfc4091eca)

Lets have a look at the matrices which are created based on these dendrograms.     
At first, we close clusters in Hierarchies. 
d5:    
![image](https://github.com/user-attachments/assets/1152e765-2d91-414e-aa02-19460e27788b)
```
Hierarchy -- Make partition     
Hierarchy -- Make permutation (as we changed the orders of clusters, pushed up the cluster of 2 nodes) 
```
Then we need to create network for better visualization:     
Choose network with removed lines at 0.05     
Recode line values (based on the distribution)     
```
Network - Create new network - Transform - Line values - Recode [0.075 0.15 0.2]
```
Frequencies of lines: 
```
7. Removed lines with values lower than 0.0500 in N6 (44)
==============================================================================
Lowest value of line:               0.05031664
Highest value of line:              1.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                0.0750]           83     36.7257           83   36.7257
 (                0.0750 ...                0.1500]           79     34.9558          162   71.6814
 (                0.1500 ...                0.2000]           33     14.6018          195   86.2832
 (                0.2000 ...                1.0000]           31     13.7168          226  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                      226    100.0000
```
And make matrix for d5 index: 
```     
File -- Network -- Export as Matrix to EPS -- Using Partition and Permutation 
```
![image](https://github.com/user-attachments/assets/12b0e38d-1f1b-426a-afec-73aa433a18f1)

The same for d6 index: 
![image](https://github.com/user-attachments/assets/852dba9c-b775-4490-9f2e-3bb93b0572cc)

![image](https://github.com/user-attachments/assets/9e1cc1ca-2d67-47f5-9a02-327836744f60)

**Check the results:** 
We can optimize partitions with the direct blockmodeling approach:   
* Choose network with removed lines 
* Choose partition for d5:   
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1         6   13.6364         6   13.6364 V018a.JOURNALISTPOINTOFVIEW
         2         2    4.5455         8   18.1818 V018b.INTERPRETATION
         3        15   34.0909        23   52.2727 V018c.CALLTOACTION
         4        14   31.8182        37   84.0909 V018e.FIRSTPERSON
         5         7   15.9091        44  100.0000 V019i.INVESTIGATIVEREPORTING
 ----------------------------------------------------------------
       Sum        44  100.0000
```
```
Network> Create Partition> Blockmodeling∗ - Optimize Partition - Structural Equivalence - RUN – Standard
```
Result: 
```
==============================================================================
Blockmodeling - Standard Version
==============================================================================
 Working...
   Repetition:     1,        Error=   168.000
 
 Time spent:  0:00:00

------------------------------------------------------------------------------
Blockmodeling using network: 7. Removed lines with values lower than 0.0500 in N6 (44)
------------------------------------------------------------------------------
Model2 description: Structural Equivalence
------------------------------------------------------------------------------

Image matrix definition:

                   1                2                3                4                5
----------------------------------------------------------------------------------------
 1:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 2:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 3:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 4:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 5:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]

Image matrix penalties:

                   1                2                3                4                5
----------------------------------------------------------------------------------------
 1:                1                1                1                1                1
 2:                1                1                1                1                1
 3:                1                1                1                1                1
 4:                1                1                1                1                1
 5:                1                1                1                1                1


Initial Image Matrix: 

         1   2   3   4   5
     1  com com  -  com  - 
     2  com com com com  - 
     3   -  com  -   -   - 
     4  com com  -   -   - 
     5   -   -   -   -   - 


Initial Error Matrix: 

           1    2    3    4    5
     1     0    0   14   24    0
     2     0    0    3    0    0
     3    14    3   12   26    0
     4    24    0   26   74    0
     5     0    0    0    0    0

Initial error = 220.000


Final Image Matrix: 

         1   2   3   4   5
     1  com com  -  com  - 
     2  com com com com  - 
     3   -  com  -   -   - 
     4  com com  -   -   - 
     5   -   -   -   -   - 


Final Error Matrix: 

           1    2    3    4    5
     1     2    0   28   19    0
     2     0    0    3    0    0
     3    28    3   12   19    0
     4    19    0   19   16    0
     5     0    0    0    0    0

Final error = 168.000
```
By default, Pajek does not take into consideration line values.     
```
==============================================================================
5. Optimized BlockModel [Structural Equivalence] of N7 using C2 [1] (44)
==============================================================================
Dimension: 44
The lowest value:  1
The highest value: 5

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1         9   20.4545         9   20.4545 V018a.JOURNALISTPOINTOFVIEW
         2         2    4.5455        11   25.0000 V018b.INTERPRETATION
         3        17   38.6364        28   63.6364 V018c.CALLTOACTION
         4         9   20.4545        37   84.0909 V019b.DOUBTINGJOURNALIST
         5         7   15.9091        44  100.0000 V019i.INVESTIGATIVEREPORTING
 ----------------------------------------------------------------
       Sum        44  100.0000
```

Now we need to compare the obtained partitions - initial and done by the model:     
* Select Initial partition     
* Select New partition    
```
Partitions> Info> Cramer’s V, Rajski, Adjusted Rand Index
```
Result: 
```
==============================================================================
Cramer's V, Rajski, Adjusted Rand Index
==============================================================================
Rows:    2. From Hierarchy H1 (44)
Columns: 5. Optimized BlockModel [Structural Equivalence] of N7 using C2 [1] (44)

Crosstabs

          |         1         2         3         4         5|      Total
-------------------------------------------------------------------------
         1|         5         0         0         1         0|          6
         2|         0         2         0         0         0|          2
         3|         0         0        14         1         0|         15
         4|         4         0         3         7         0|         14
         5|         0         0         0         0         7|          7
-------------------------------------------------------------------------
     Total|         9         2        17         9         7|         44


Warning: 23 cells (92.00%) have expected frequencies less than 5!
         The minimum expected cell frequency is 0.09!
---------------------------------------------------------------------
Chi-Square: 123.69299720
Cramer's V: 0.83833234
--------------------------------
Rajski(C1 <-> C2): 0.51071062
Rajski(C1 -> C2): 0.67292133
Rajski(C1 <- C2): 0.67934866
--------------------------------
Adjusted Rand Index: 0.55104619
--------------------------------
```
Lets draw matrix using d5 index and optimized partition:     
* Choose partition Optimized 
* Partition - Make Permutation 
* Network with recoded line values 
![image](https://github.com/user-attachments/assets/8ba0b3c1-e50b-4659-8690-9312fae00cc0)

Lets optimize also for d6     
Partition:     
```
3. From Hierarchy H2 (44)
==============================================================================
Dimension: 44
The lowest value:  1
The highest value: 5

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1         4    9.0909         4    9.0909 V018a.JOURNALISTPOINTOFVIEW
         2         2    4.5455         6   13.6364 V018b.INTERPRETATION
         3        18   40.9091        24   54.5455 V018c.CALLTOACTION
         4        13   29.5455        37   84.0909 V018e.FIRSTPERSON
         5         7   15.9091        44  100.0000 V019a.INFOJUDICIALPROCESS
 ----------------------------------------------------------------
       Sum        44  100.0000
```
Result: 
```
==============================================================================
Blockmodeling - Standard Version
==============================================================================
 Working...
   Repetition:     1,        Error=   170.000
 
 Time spent:  0:00:00

------------------------------------------------------------------------------
Blockmodeling using network: 7. Removed lines with values lower than 0.0500 in N6 (44)
------------------------------------------------------------------------------
Model2 description: Structural Equivalence
------------------------------------------------------------------------------

Image matrix definition:

                   1                2                3                4                5
----------------------------------------------------------------------------------------
 1:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 2:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 3:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 4:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 5:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]

Image matrix penalties:

                   1                2                3                4                5
----------------------------------------------------------------------------------------
 1:                1                1                1                1                1
 2:                1                1                1                1                1
 3:                1                1                1                1                1
 4:                1                1                1                1                1
 5:                1                1                1                1                1


Initial Image Matrix: 

         1   2   3   4   5
     1  com com  -  com com
     2  com com com com com
     3   -  com  -   -   - 
     4  com com  -   -   - 
     5  com com  -   -  com


Initial Error Matrix: 

           1    2    3    4    5
     1     0    0    5   18    1
     2     0    0   17    0    0
     3     5   17    8   12    2
     4    18    0   12   16   39
     5     1    0    2   39    0

Initial error = 212.000


Final Image Matrix: 

         1   2   3   4   5
     1  com com  -  com com
     2  com  -  com com com
     3   -  com  -   -   - 
     4  com com  -   -   - 
     5  com com  -   -  com


Final Error Matrix: 

           1    2    3    4    5
     1     0    0   15   16    9
     2     0    0    7    0    0
     3    15    7    8    7   10
     4    16    0    7    8   10
     5     9    0   10   10    6

Final error = 170.000
```
Compare: 
* Choose partition from Hierarchy 
* Choose Optimized BlockModel 
* Partitions -- Info 
```
==============================================================================
Cramer's V, Rajski, Adjusted Rand Index
==============================================================================
Rows:    3. From Hierarchy H2 (44)
Columns: 6. Optimized BlockModel [Structural Equivalence] of N7 using C3 [1] (44)

Crosstabs

          |         1         2         3         4         5|      Total
-------------------------------------------------------------------------
         1|         4         0         0         0         0|          4
         2|         1         1         0         0         0|          2
         3|         0         0        18         0         0|         18
         4|         0         0         1         9         3|         13
         5|         2         0         0         0         5|          7
-------------------------------------------------------------------------
     Total|         7         1        19         9         8|         44


Warning: 23 cells (92.00%) have expected frequencies less than 5!
         The minimum expected cell frequency is 0.05!
---------------------------------------------------------------------
Chi-Square: 105.65198711
Cramer's V: 0.77478731
--------------------------------
Rajski(C1 <-> C2): 0.58460690
Rajski(C1 -> C2): 0.73817664
Rajski(C1 <- C2): 0.73753827
--------------------------------
Adjusted Rand Index: 0.74121078
--------------------------------
```
Optimized partition: 
```
==============================================================================
6. Optimized BlockModel [Structural Equivalence] of N7 using C3 [1] (44)
==============================================================================
Dimension: 44
The lowest value:  1
The highest value: 5

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1         7   15.9091         7   15.9091 V018a.JOURNALISTPOINTOFVIEW
         2         1    2.2727         8   18.1818 V018d.QUALIFYINGADJECTIVES
         3        19   43.1818        27   61.3636 V018c.CALLTOACTION
         4         9   20.4545        36   81.8182 V018e.FIRSTPERSON
         5         8   18.1818        44  100.0000 V019c.DOUBTINGOTHER
 ----------------------------------------------------------------
       Sum        44  100.0000
```
Matrix for d6 with Optimized partition: 
![image](https://github.com/user-attachments/assets/4dd89c42-a440-44ac-98ed-f4b0f49e8734)

### Blockmodeling direct 

Structural equivalence, 5 clusters:     
```
==============================================================================
Blockmodeling - Standard Version
==============================================================================
 Working...
   Repetition:     1,        Error=   192.000
   Repetition:     4,        Error=   178.000
   Repetition:    28,        Error=   178.000
   Repetition:    46,        Error=   168.000
   Repetition:    82,        Error=   168.000
   Repetition:    88,        Error=   168.000
 
 Time spent:  0:00:04

------------------------------------------------------------------------------
Blockmodeling using network: 7. Removed lines with values lower than 0.0500 in N6 (44)
------------------------------------------------------------------------------
Model2 description: Structural Equivalence
------------------------------------------------------------------------------

Image matrix definition:

                   1                2                3                4                5
----------------------------------------------------------------------------------------
 1:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 2:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 3:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 4:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 5:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]

Image matrix penalties:

                   1                2                3                4                5
----------------------------------------------------------------------------------------
 1:                1                1                1                1                1
 2:                1                1                1                1                1
 3:                1                1                1                1                1
 4:                1                1                1                1                1
 5:                1                1                1                1                1


Final Image Matrix (for the first obtained solution): 

         1   2   3   4   5
     1   -   -   -   -   - 
     2   -   -  com com  - 
     3   -  com com com  - 
     4   -  com com com com
     5   -   -   -  com  - 


Final Error Matrix (for the first obtained solution): 

           1    2    3    4    5
     1     0    1    0    4    4
     2     1    4    6    3   13
     3     0    6    2    0   24
     4     4    3    0    0   16
     5     4   13   24   16   20

Final error = 168.000 (3 solutions)

```
Results: 
```
7. BlockModel [Structural Equivalence] of N7 [1] (44)
==============================================================================
Dimension: 44
The lowest value:  1
The highest value: 5

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1        10   22.7273        10   22.7273 V019i.INVESTIGATIVEREPORTING
         2         5   11.3636        15   34.0909 V019a.INFOJUDICIALPROCESS
         3         8   18.1818        23   52.2727 V019c.DOUBTINGOTHER
         4         4    9.0909        27   61.3636 V018a.JOURNALISTPOINTOFVIEW
         5        17   38.6364        44  100.0000 V018c.CALLTOACTION
 ----------------------------------------------------------------
       Sum        44  100.0000


==============================================================================
8. BlockModel [Structural Equivalence] of N7 [2] (44)
==============================================================================
Dimension: 44
The lowest value:  1
The highest value: 5

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1         9   20.4545         9   20.4545 V018a.JOURNALISTPOINTOFVIEW
         2         3    6.8182        12   27.2727 V018b.INTERPRETATION
         3         5   11.3636        17   38.6364 V019a.INFOJUDICIALPROCESS
         4         9   20.4545        26   59.0909 V019i.INVESTIGATIVEREPORTING
         5        18   40.9091        44  100.0000 V018c.CALLTOACTION
 ----------------------------------------------------------------
       Sum        44  100.0000


==============================================================================
9. BlockModel [Structural Equivalence] of N7 [3] (44)
==============================================================================
Dimension: 44
The lowest value:  1
The highest value: 5

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1         9   20.4545         9   20.4545 V019i.INVESTIGATIVEREPORTING
         2         4    9.0909        13   29.5455 V018a.JOURNALISTPOINTOFVIEW
         3         8   18.1818        21   47.7273 V019c.DOUBTINGOTHER
         4         5   11.3636        26   59.0909 V019a.INFOJUDICIALPROCESS
         5        18   40.9091        44  100.0000 V018c.CALLTOACTION
 ----------------------------------------------------------------
       Sum        44  100.0000
```
### Results - 1 
Indirect blockmodeling:     
`01_Matrix d5_2.eps` --> `01_Matrix_D5_color.png`    
![01_Matrix_D5_color](https://github.com/user-attachments/assets/58d147aa-2171-430c-ab6e-fcc6d8cda3d2)

`01_Matrix_d6` --> `01_Matrix_D6_color.png`
![01_Matrix_D6_color](https://github.com/user-attachments/assets/7f822802-5be9-4242-9b69-2263a5e2187b)

### Results - 2 
Optimized partition 

```
FIRST: take a partition (clustering) C1 and transform it into a hierarchy
Partition/Make hierarchy [yes, no]
open the hierarchy (double click on the field) and using Edit/Push Up/Down change the order of clusters. Using Edit/Change type make a new partition and permutation
Hierarchy/Make partition
Hierarchy/Make permutation
create a matrix display of the network (matrix2.pdf) using partition and permutation.
```
Picture will be here: 

![image](https://github.com/user-attachments/assets/66383939-8dd4-44bf-9ce1-52afff23c3d0)

![P1_Matrix_d5_optimized_reordered](https://github.com/user-attachments/assets/35a72f4f-138f-4b18-b7e5-2f8ead556dfb)


## Online media 
### Preparation 
```
9. C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\ANR-Lab General\Projects\Журналисты\Networks\Networks 2\1-mode\1-mode_Media sources\1-mode_Media sources\01_online.net (44)
==============================================================================
Number of vertices (n): 44
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              4              0
Number of lines with value#1           1930              0
----------------------------------------------------------
Total number of lines                  1934              0
----------------------------------------------------------
Number of loops                          44              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.99896694
Average Degree = 87.90909091
```
Get loops -- the number of observations each indicator was mentioned in: 
```
2. Loops from N9 (44)
==============================================================================
Dimension: 44
The lowest value:                       251.0000
The highest value:                    21333.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1         4                  21333.0000   V018d.QUALIFYINGADJECTIVES
         2         2                  17572.0000   V018b.INTERPRETATION
         3        30                  13317.0000   V022a.PERSONALIZATION
         4        10                  11181.0000   V019e.CRICTICISMOTHER
         5         1                  11129.0000   V018a.JOURNALISTPOINTOFVIEW
         6        33                  10326.0000   V022d.EMOTIONS
         7        32                   9625.0000   V022c.SENSATIONALISM
         8        24                   6963.0000   V021a.IMPACTONEVERYDAYLIFE
         9         6                   6914.0000   V019a.INFOJUDICIALPROCESS
        10        27                   6177.0000   V021d.CONSUMERINFORMATION
        11        31                   6119.0000   V022b.PRIVATELIFE
        12        38                   6038.0000   V023d.LOCALIMPACT
        13        41                   5878.0000   V023g.CONTEXTUALBACKGROUNDINFO
        14         8                   4946.0000   V019c.DOUBTINGOTHER
        15        39                   4726.0000   V023e.SOCIALCOMMUNITYIMPACT
        16        35                   4693.0000   V023a.CITIZENREACTIONS
        17        18                   4419.0000   V010c.POSITIVEIMAGE
        18        26                   3393.0000   V021c.TIPSANDADVICE2
        19        13                   3305.0000   V019h.EXTERNALINVESTIGATION
        20        12                   3186.0000   V019g.UNCOVERINGOTHER
        21         5                   3015.0000   V018e.FIRSTPERSON
        22        36                   2748.0000   V023b.CITIZENDEMAND
        23        34                   2641.0000   V022e.MORBIDITY
        24        28                   2438.0000   V021e.CONSUMERADVICE
        25        43                   2391.0000   V023i.INFOCITIZENACTIVITIES
        26         9                   2318.0000   V019d.CRITICISMJOURNALIST
        27         7                   2266.0000   V019b.DOUBTINGJOURNALIST
        28         3                   2118.0000   V018c.CALLTOACTION
        29        25                   2043.0000   V021b.TIPSANDADVICE1
        30        40                   2031.0000   V023f.EDUCATINGONDUTIESANDRIGHTS
        31        16                   1979.0000   V010a.DEFENSEACTIVITIES
        32        37                   1860.0000   V023c.CREDIBILITYOFCITIZENS
        33        19                   1308.0000   V010d.PROGRESSSUCESS
        34        22                   1115.0000   V010g.PROMOTIONOFTHECOUNTRY
        35        21                    935.0000   V010f.NATIONALTRIUMPHS
        36        11                    930.0000   V019f.UNCOVERINGJOURNALIST
        37        17                    871.0000   V010b.DEFENSEPOLICIES
        38        20                    733.0000   V010e.COMPARISONTOOTHERCOUNTRIES
        39        14                    718.0000   V019i.INVESTIGATIVEREPORTING
        40        29                    646.0000   V021f.PERSONALASSISTANCE
        41        42                    603.0000   V023h.CITIZENQUESTIONS
        42        44                    528.0000   V023j.SUPPORTOFCITIZENMOVEMENTS
        43        23                    332.0000   V010h.PATRIOTISM
        44        15                    251.0000   V019j.CONFLICT
--------------------------------------------------------
Sum (all values):                    198058.0000
``` 
Remove loops     
Arcs to edges [MAX] or [MIN] (in this case, they are equivalent)     
Line values     
```
11. Bidirected Arcs to Edges (MAX) of N10 (44)
==============================================================================
Lowest value of line:               1.00000000
Highest value of line:           9529.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                1.0000]            2      0.2116            2    0.2116
 (                1.0000 ...             1059.6667]          827     87.5132          829   87.7249
 (             1059.6667 ...             2118.3333]           78      8.2540          907   95.9788
 (             2118.3333 ...             3177.0000]           21      2.2222          928   98.2011
 (             3177.0000 ...             4235.6667]            7      0.7407          935   98.9418
 (             4235.6667 ...             5294.3333]            4      0.4233          939   99.3651
 (             5294.3333 ...             6353.0000]            3      0.3175          942   99.6825
 (             6353.0000 ...             7411.6667]            1      0.1058          943   99.7884
 (             7411.6667 ...             8470.3333]            1      0.1058          944   99.8942
 (             8470.3333 ...             9529.0000]            1      0.1058          945  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                      945    100.0000
```
Normalize by Max 
```
12. Normalize line values of N11 according to their Max (44)
==============================================================================
Lowest value of line:               0.00010494
Highest value of line:              1.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                0.0001]            0      0.0000            0    0.0000
 (                0.0001 ...                0.1112]          829     87.7249          829   87.7249
 (                0.1112 ...                0.2223]           78      8.2540          907   95.9788
 (                0.2223 ...                0.3334]           20      2.1164          927   98.0952
 (                0.3334 ...                0.4445]            8      0.8466          935   98.9418
 (                0.4445 ...                0.5556]            4      0.4233          939   99.3651
 (                0.5556 ...                0.6667]            3      0.3175          942   99.6825
 (                0.6667 ...                0.7778]            1      0.1058          943   99.7884
 (                0.7778 ...                0.8889]            1      0.1058          944   99.8942
 (                0.8889 ...                1.0000]            1      0.1058          945  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                      945    100.0000
```
Then we should remove some lines with low values. By trying different thresholds, I decided to choose 0.05 (5% of links) -- as in Print media.      
Remove -- Lines with value -- Lower than 0.05   
```
13. Removed lines with values lower than 0.0500 in N12 (44)
==============================================================================
Lowest value of line:               0.05037255
Highest value of line:              1.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                0.0504]            0      0.0000            0    0.0000
 (                0.0504 ...                0.1559]          191     74.9020          191   74.9020
 (                0.1559 ...                0.2614]           37     14.5098          228   89.4118
 (                0.2614 ...                0.3669]           11      4.3137          239   93.7255
 (                0.3669 ...                0.4724]            8      3.1373          247   96.8627
 (                0.4724 ...                0.5779]            2      0.7843          249   97.6471
 (                0.5779 ...                0.6835]            4      1.5686          253   99.2157
 (                0.6835 ...                0.7890]            0      0.0000          253   99.2157
 (                0.7890 ...                0.8945]            1      0.3922          254   99.6078
 (                0.8945 ...                1.0000]            1      0.3922          255  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                      255    100.0000
```
This network we use for blockmodeling. 

### Blockmodeling indirect      
We use indirect approach.    
```
Cluster -- Create complete cluster 
Operations -- Network + Cluster - Dissimilarity -- Network Based -- d5 - Corrected Euclidean-like dissimilarity   
```   
We choose this dissimilarity as it considers also the values of lines.    
Dendrograms is created:     
d5    
![image](https://github.com/user-attachments/assets/7ba9c01b-73f1-4b32-a6db-3c205acebd1c)

Lets have a look at the matrices which are created based on these dendrograms.     
At first, we close clusters in Hierarchies. 
d5:    
![image](https://github.com/user-attachments/assets/dba68884-0b5d-49db-87c7-52edd62e6e58)
```
Hierarchy -- Make partition     
Hierarchy -- Make permutation (as we changed the orders of clusters, pushed up the cluster of 2 nodes) 
```
Then we need to create network for better visualization:     
Choose network with removed lines at 0.05     
Recode line values (based on the distribution)     
```
Network - Create new network - Transform - Line values - Recode [0.075 0.15 0.2]
```
Frequencies of lines: 
```
         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                0.0750]           75     29.4118           75   29.4118
 (                0.0750 ...                0.1500]          107     41.9608          182   71.3725
 (                0.1500 ...                0.2000]           27     10.5882          209   81.9608
 (                0.2000 ...                1.0000]           46     18.0392          255  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                      255    100.0000
```
And make matrix for d5 index: 
```     
File -- Network -- Export as Matrix to EPS -- Using Partition and Permutation 
```
![image](https://github.com/user-attachments/assets/6498bff7-81d5-4471-abdd-57c03d7881c2)

**Check the results:** 
We can optimize partitions with the direct blockmodeling approach:   
* Choose network with removed lines  - 13. Online media - Removed lines with values lower than 0.0500 in N12 (44) 
* Choose partition for d5 - 4. From Hierarchy H3 (44):   
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1         3    6.8182         3    6.8182 V018a.JOURNALISTPOINTOFVIEW
         2         9   20.4545        12   27.2727 V018c.CALLTOACTION
         3        13   29.5455        25   56.8182 V019a.INFOJUDICIALPROCESS
         4         5   11.3636        30   68.1818 V019e.CRICTICISMOTHER
         5        14   31.8182        44  100.0000 V019f.UNCOVERINGJOURNALIST
 ----------------------------------------------------------------
       Sum        44  100.0000
```
```
Network> Create Partition> Blockmodeling∗ - Optimize Partition - Structural Equivalence - RUN – Standard
```
Result: 
```
Blockmodeling using network: 13. Online media - Removed lines with values lower than 0.0500 in N12 (44)
------------------------------------------------------------------------------
Model2 description: Structural Equivalence
------------------------------------------------------------------------------

Image matrix definition:

                   1                2                3                4                5
----------------------------------------------------------------------------------------
 1:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 2:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 3:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 4:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 5:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]

Image matrix penalties:

                   1                2                3                4                5
----------------------------------------------------------------------------------------
 1:                1                1                1                1                1
 2:                1                1                1                1                1
 3:                1                1                1                1                1
 4:                1                1                1                1                1
 5:                1                1                1                1                1


Initial Image Matrix: 

         1   2   3   4   5
     1  com com com com  - 
     2  com  -   -   -   - 
     3  com  -  com com  - 
     4  com  -  com com  - 
     5   -   -   -   -   - 


Initial Error Matrix: 

           1    2    3    4    5
     1     0    1    1    0   12
     2     1    8   16   20    3
     3     1   16   56   13    4
     4     0   20   13    0    1
     5    12    3    4    1    2

Initial error = 208.000


Final Image Matrix: 

         1   2   3   4   5
     1  com com com com  - 
     2  com  -   -  com  - 
     3  com  -  com com  - 
     4  com com com com  - 
     5   -   -   -   -   - 


Final Error Matrix: 

           1    2    3    4    5
     1     0    4    7    0   23
     2     4   14   14    2    6
     3     7   14    6    0    8
     4     0    2    0    0    1
     5    23    6    8    1    8

Final error = 158.000
```
By default, Pajek does not take into consideration line values.     
```
5. Optimized BlockModel [Structural Equivalence] of N13 using C4 [1] (44)
==============================================================================
Dimension: 44
The lowest value:  1
The highest value: 5

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1         5   11.3636         5   11.3636 V018a.JOURNALISTPOINTOFVIEW
         2         9   20.4545        14   31.8182 V018e.FIRSTPERSON
         3         9   20.4545        23   52.2727 V019c.DOUBTINGOTHER
         4         3    6.8182        26   59.0909 V019e.CRICTICISMOTHER
         5        18   40.9091        44  100.0000 V018c.CALLTOACTION
 ----------------------------------------------------------------
       Sum        44  100.0000
```

Now we need to compare the obtained partitions - initial and done by the model:     
* Select Initial partition     
* Select New partition (Optimized)     
```
Partitions> Info> Cramer’s V, Rajski, Adjusted Rand Index
```
Result: 
```
Cramer's V, Rajski, Adjusted Rand Index
==============================================================================
Rows:    4. From Hierarchy H3 (44)
Columns: 5. Optimized BlockModel [Structural Equivalence] of N13 using C4 [1] (44)

Crosstabs

          |         1         2         3         4         5|      Total
-------------------------------------------------------------------------
         1|         3         0         0         0         0|          3
         2|         0         5         0         0         4|          9
         3|         1         3         9         0         0|         13
         4|         1         1         0         3         0|          5
         5|         0         0         0         0        14|         14
-------------------------------------------------------------------------
     Total|         5         9         9         3        18|         44


Warning: 23 cells (92.00%) have expected frequencies less than 5!
         The minimum expected cell frequency is 0.20!
---------------------------------------------------------------------
Chi-Square: 98.20900285
Cramer's V: 0.74699779
--------------------------------
Rajski(C1 <-> C2): 0.49102892
Rajski(C1 -> C2): 0.66646804
Rajski(C1 <- C2): 0.65100229
--------------------------------
Adjusted Rand Index: 0.56108520
--------------------------------
```
Lets draw matrix using d5 index and optimized partition:     
* Choose partition Optimized 
* Partition - Make Permutation 
* Network with recoded line values 

![image](https://github.com/user-attachments/assets/656f91fd-b47f-44a8-b8fd-3146e337b0e5)

### Results 
Optimized partition 

```
take a partition (clustering) C1 and transform it into a hierarchy
Partition/Make hierarchy [yes, no]
open the hierarchy (double click on the field) and using Edit/Push Up/Down change the order of clusters. Using Edit/Change type make a new partition and permutation
Hierarchy/Make partition
Hierarchy/Make permutation
create a matrix display of the network (matrix2.pdf) using partition and permutation.
```
Picture will be here: 
![image](https://github.com/user-attachments/assets/70b398c5-e4d4-447c-8718-54331a0d1799)

![On1_Matrix_d5_optimized_reordered](https://github.com/user-attachments/assets/f19b98de-39c9-4912-ae73-d9a475df11bd)

## Radio
### Preparation 
```
16. C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\ANR-Lab General\Projects\Журналисты\Networks\Networks 2\1-mode\1-mode_Media sources\1-mode_Media sources\01_radio.net (44)
==============================================================================
Number of vertices (n): 44
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1             16              0
Number of lines with value#1           1920              0
----------------------------------------------------------
Total number of lines                  1936              0
----------------------------------------------------------
Number of loops                          44              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 1.00000000
Average Degree = 88.00000000
```
Get loops -- the number of observations each indicator was mentioned in: 
```
3. Loops from N16 (44)
==============================================================================
Dimension: 44
The lowest value:                        55.0000
The highest value:                     3919.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1         4                   3919.0000   V018d.QUALIFYINGADJECTIVES
         2         2                   3381.0000   V018b.INTERPRETATION
         3        10                   2299.0000   V019e.CRICTICISMOTHER
         4         1                   2091.0000   V018a.JOURNALISTPOINTOFVIEW
         5        38                   2057.0000   V023d.LOCALIMPACT
         6        24                   2051.0000   V021a.IMPACTONEVERYDAYLIFE
         7         6                   2017.0000   V019a.INFOJUDICIALPROCESS
         8         5                   1883.0000   V018e.FIRSTPERSON
         9        39                   1450.0000   V023e.SOCIALCOMMUNITYIMPACT
        10        27                   1369.0000   V021d.CONSUMERINFORMATION
        11        41                   1353.0000   V023g.CONTEXTUALBACKGROUNDINFO
        12        30                   1347.0000   V022a.PERSONALIZATION
        13        35                   1291.0000   V023a.CITIZENREACTIONS
        14        33                   1179.0000   V022d.EMOTIONS
        15         8                   1174.0000   V019c.DOUBTINGOTHER
        16        32                   1034.0000   V022c.SENSATIONALISM
        17        43                    924.0000   V023i.INFOCITIZENACTIVITIES
        18        18                    908.0000   V010c.POSITIVEIMAGE
        19         7                    872.0000   V019b.DOUBTINGJOURNALIST
        20        13                    808.0000   V019h.EXTERNALINVESTIGATION
        21        40                    794.0000   V023f.EDUCATINGONDUTIESANDRIGHTS
        22        36                    720.0000   V023b.CITIZENDEMAND
        23        12                    615.0000   V019g.UNCOVERINGOTHER
        24         3                    598.0000   V018c.CALLTOACTION
        25         9                    597.0000   V019d.CRITICISMJOURNALIST
        26        16                    593.0000   V010a.DEFENSEACTIVITIES
        27        28                    587.0000   V021e.CONSUMERADVICE
        28        22                    557.0000   V010g.PROMOTIONOFTHECOUNTRY
        29        25                    522.0000   V021b.TIPSANDADVICE1
        30        19                    486.0000   V010d.PROGRESSSUCESS
        31        37                    462.0000   V023c.CREDIBILITYOFCITIZENS
        32        31                    452.0000   V022b.PRIVATELIFE
        33        26                    424.0000   V021c.TIPSANDADVICE2
        34        34                    332.0000   V022e.MORBIDITY
        35        17                    295.0000   V010b.DEFENSEPOLICIES
        36        21                    240.0000   V010f.NATIONALTRIUMPHS
        37        20                    221.0000   V010e.COMPARISONTOOTHERCOUNTRIES
        38        14                    176.0000   V019i.INVESTIGATIVEREPORTING
        39        42                    153.0000   V023h.CITIZENQUESTIONS
        40        11                    138.0000   V019f.UNCOVERINGJOURNALIST
        41        44                    137.0000   V023j.SUPPORTOFCITIZENMOVEMENTS
        42        29                    132.0000   V021f.PERSONALASSISTANCE
        43        23                     95.0000   V010h.PATRIOTISM
        44        15                     55.0000   V019j.CONFLICT
``` 
Remove loops     
Arcs to edges [MAX] or [MIN] (in this case, they are equivalent)     
Line values     
```
18. Bidirected Arcs to Edges (MAX) of N17 (44)
==============================================================================
Lowest value of line:               1.00000000
Highest value of line:           1660.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                1.0000]            8      0.8457            8    0.8457
 (                1.0000 ...              185.3333]          767     81.0782          775   81.9239
 (              185.3333 ...              369.6667]          113     11.9450          888   93.8689
 (              369.6667 ...              554.0000]           37      3.9112          925   97.7801
 (              554.0000 ...              738.3333]           13      1.3742          938   99.1543
 (              738.3333 ...              922.6667]            4      0.4228          942   99.5772
 (              922.6667 ...             1107.0000]            1      0.1057          943   99.6829
 (             1107.0000 ...             1291.3333]            1      0.1057          944   99.7886
 (             1291.3333 ...             1475.6667]            1      0.1057          945   99.8943
 (             1475.6667 ...             1660.0000]            1      0.1057          946  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                      946    100.0000
```
Normalize by Max 
```
19. Normalize line values of N18 according to their Max (44)
==============================================================================
Lowest value of line:               0.00060241
Highest value of line:              1.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                0.0006]            0      0.0000            0    0.0000
 (                0.0006 ...                0.1116]          775     81.9239          775   81.9239
 (                0.1116 ...                0.2227]          113     11.9450          888   93.8689
 (                0.2227 ...                0.3337]           37      3.9112          925   97.7801
 (                0.3337 ...                0.4448]           13      1.3742          938   99.1543
 (                0.4448 ...                0.5558]            4      0.4228          942   99.5772
 (                0.5558 ...                0.6669]            1      0.1057          943   99.6829
 (                0.6669 ...                0.7779]            1      0.1057          944   99.7886
 (                0.7779 ...                0.8890]            1      0.1057          945   99.8943
 (                0.8890 ...                1.0000]            1      0.1057          946  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                      946    100.0000
```
Then we should remove some lines with low values. By trying different thresholds, I decided to choose 0.05 (5% of links) -- as in Print, and Online media.      
Remove -- Lines with value -- Lower than 0.05   
```
20. Removed lines with values lower than 0.0500 in N19 (44)
==============================================================================
Lowest value of line:               0.05000000
Highest value of line:              1.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                0.0500]            3      0.8696            3    0.8696
 (                0.0500 ...                0.1556]          234     67.8261          237   68.6957
 (                0.1556 ...                0.2611]           69     20.0000          306   88.6957
 (                0.2611 ...                0.3667]           25      7.2464          331   95.9420
 (                0.3667 ...                0.4722]            9      2.6087          340   98.5507
 (                0.4722 ...                0.5778]            1      0.2899          341   98.8406
 (                0.5778 ...                0.6833]            1      0.2899          342   99.1304
 (                0.6833 ...                0.7889]            1      0.2899          343   99.4203
 (                0.7889 ...                0.8944]            1      0.2899          344   99.7101
 (                0.8944 ...                1.0000]            1      0.2899          345  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                      345    100.0000
```
This network we use for blockmodeling. 

### Blockmodeling indirect      
We use indirect approach.    
```
Cluster -- Create complete cluster 
Operations -- Network + Cluster - Dissimilarity -- Network Based -- d5 - Corrected Euclidean-like dissimilarity   
```   
We choose this dissimilarity as it considers also the values of lines.    
Dendrograms is created:     
d5    
![image](https://github.com/user-attachments/assets/95672ac7-966e-40ee-aeec-08d3b1877896)

Lets have a look at the matrices which are created based on these dendrograms.     
At first, we close clusters in Hierarchies. 
d5:    
![image](https://github.com/user-attachments/assets/baefef58-5a26-4fcf-9b03-baa1d725c911)

```
Hierarchy -- Make partition     
Hierarchy -- Make permutation (as we changed the position of cluster with 2 nodes) 
```
Then we need to create network for better visualization:     
Choose network with removed lines at 0.05     
Recode line values (based on the distribution)     
```
Network - Create new network - Transform - Line values - Recode [0.075 0.15 0.2]
```
Frequencies of lines: 
```
         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                0.0750]          104     30.1449          104   30.1449
 (                0.0750 ...                0.1500]          123     35.6522          227   65.7971
 (                0.1500 ...                0.2000]           48     13.9130          275   79.7101
 (                0.2000 ...                1.0000]           70     20.2899          345  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                      345    100.0000
```
And make matrix for d5 index: 
```     
File -- Network -- Export as Matrix to EPS -- Using Partition and Permutation 
```
![image](https://github.com/user-attachments/assets/146c19e8-074a-4ca5-99f7-25529f81a2cb)

**Check the results:** 
We can optimize partitions with the direct blockmodeling approach:   
* Choose network with removed lines  - 20. Radio -- Removed lines with values lower than 0.0500 in N19 (44) 
* Choose partition for d5 - 7. From Hierarchy H5 (44):    
```
  Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1        10   22.7273        10   22.7273 V018a.JOURNALISTPOINTOFVIEW
         2         2    4.5455        12   27.2727 V018b.INTERPRETATION
         3        13   29.5455        25   56.8182 V018c.CALLTOACTION
         4        10   22.7273        35   79.5455 V019b.DOUBTINGJOURNALIST
         5         9   20.4545        44  100.0000 V019f.UNCOVERINGJOURNALIST
 ----------------------------------------------------------------
       Sum        44  100.0000
```
```
Network> Create Partition> Blockmodeling∗ - Optimize Partition - Structural Equivalence - RUN – Standard
```
Result: 
```
Blockmodeling using network: 20. Radio -- Removed lines with values lower than 0.0500 in N19 (44)
------------------------------------------------------------------------------
Model2 description: Structural Equivalence
------------------------------------------------------------------------------

Image matrix definition:

                   1                2                3                4                5
----------------------------------------------------------------------------------------
 1:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 2:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 3:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 4:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 5:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]

Image matrix penalties:

                   1                2                3                4                5
----------------------------------------------------------------------------------------
 1:                1                1                1                1                1
 2:                1                1                1                1                1
 3:                1                1                1                1                1
 4:                1                1                1                1                1
 5:                1                1                1                1                1


Initial Image Matrix: 

         1   2   3   4   5
     1  com com  -  com  - 
     2  com com com com  - 
     3   -  com  -   -   - 
     4  com com  -  com  - 
     5   -   -   -   -   - 


Initial Error Matrix: 

           1    2    3    4    5
     1     0    0   65    4    1
     2     0    0    0    0    1
     3    65    0   56   13    3
     4     4    0   13   40    1
     5     1    1    3    1    0

Initial error = 272.000


Final Image Matrix: 

         1   2   3   4   5
     1  com com  -  com  - 
     2  com com com com  - 
     3   -  com  -   -   - 
     4  com com  -   -   - 
     5   -   -   -   -   - 


Final Error Matrix: 

           1    2    3    4    5
     1     0    0   18   10    1
     2     0    0    4    1    1
     3    18    4   16   20    2
     4    10    1   20   50    2
     5     1    1    2    2    0

Final error = 184.000
```
By default, Pajek does not take into consideration line values.     
```
8. Optimized BlockModel [Structural Equivalence] of N20 using C7 [1] (44)
==============================================================================
Dimension: 44
The lowest value:  1
The highest value: 5

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1         9   20.4545         9   20.4545 V018e.FIRSTPERSON
         2         4    9.0909        13   29.5455 V018a.JOURNALISTPOINTOFVIEW
         3         9   20.4545        22   50.0000 V010a.DEFENSEACTIVITIES
         4        13   29.5455        35   79.5455 V018c.CALLTOACTION
         5         9   20.4545        44  100.0000 V019f.UNCOVERINGJOURNALIST
 ----------------------------------------------------------------
       Sum        44  100.0000
```

Now we need to compare the obtained partitions - initial and done by the model:     
* Select Initial partition     
* Select New partition (Optimized)     
```
Partitions> Info> Cramer’s V, Rajski, Adjusted Rand Index
```
Result: 
```
Cramer's V, Rajski, Adjusted Rand Index
==============================================================================
Rows:    7. From Hierarchy H5 (44)
Columns: 8. Optimized BlockModel [Structural Equivalence] of N20 using C7 [1] (44)

Crosstabs

          |         1         2         3         4         5|      Total
-------------------------------------------------------------------------
         1|         8         2         0         0         0|         10
         2|         0         2         0         0         0|          2
         3|         0         0         9         4         0|         13
         4|         1         0         0         9         0|         10
         5|         0         0         0         0         9|          9
-------------------------------------------------------------------------
     Total|         9         4         9        13         9|         44


Warning: 25 cells (100.00%) have expected frequencies less than 5!
         The minimum expected cell frequency is 0.18!
---------------------------------------------------------------------
Chi-Square: 120.22038133
Cramer's V: 0.82648070
--------------------------------
Rajski(C1 <-> C2): 0.63253443
Rajski(C1 -> C2): 0.76161877
Rajski(C1 <- C2): 0.78867539
--------------------------------
Adjusted Rand Index: 0.65263002
--------------------------------
```
Lets draw matrix using d5 index and optimized partition:     
* Choose partition Optimized 
* Partition - Make Permutation 
* Network with recoded line values 

![image](https://github.com/user-attachments/assets/5d778a7d-b536-4dc6-a78c-cd19c4779ea7)

### Results 
Optimized partition 

```
take a partition (clustering) C1 and transform it into a hierarchy
Partition/Make hierarchy [yes, no]
open the hierarchy (double click on the field) and using Edit/Push Up/Down change the order of clusters. Using Edit/Change type make a new partition and permutation
Hierarchy/Make partition
Hierarchy/Make permutation
create a matrix display of the network using partition and permutation.
```
Picture is here: 
![image](https://github.com/user-attachments/assets/70b398c5-e4d4-447c-8718-54331a0d1799)

![R1_d5_optimized_reordered_color](https://github.com/user-attachments/assets/9a993104-b3f6-4f16-9deb-27fe6b261c71)

## TV 
### Preparation 
```
23. C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\ANR-Lab General\Projects\Журналисты\Networks\Networks 2\1-mode\1-mode_Media sources\1-mode_Media sources\01_tv.net (44)
==============================================================================
Number of vertices (n): 44
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1             16              0
Number of lines with value#1           1910              0
----------------------------------------------------------
Total number of lines                  1926              0
----------------------------------------------------------
Number of loops                          44              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.99483471
Average Degree = 87.54545455
```
Get loops -- the number of observations each indicator was mentioned in: 
```
      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1         4                   7289.0000   V018d.QUALIFYINGADJECTIVES
         2         2                   6528.0000   V018b.INTERPRETATION
         3        33                   4108.0000   V022d.EMOTIONS
         4        10                   3891.0000   V019e.CRICTICISMOTHER
         5         1                   3766.0000   V018a.JOURNALISTPOINTOFVIEW
         6        32                   3349.0000   V022c.SENSATIONALISM
         7        30                   3235.0000   V022a.PERSONALIZATION
         8        35                   2976.0000   V023a.CITIZENREACTIONS
         9         5                   2854.0000   V018e.FIRSTPERSON
        10        24                   2754.0000   V021a.IMPACTONEVERYDAYLIFE
        11         6                   2737.0000   V019a.INFOJUDICIALPROCESS
        12        38                   2736.0000   V023d.LOCALIMPACT
        13        39                   2000.0000   V023e.SOCIALCOMMUNITYIMPACT
        14        41                   1963.0000   V023g.CONTEXTUALBACKGROUNDINFO
        15         8                   1851.0000   V019c.DOUBTINGOTHER
        16        18                   1560.0000   V010c.POSITIVEIMAGE
        17        36                   1493.0000   V023b.CITIZENDEMAND
        18        27                   1258.0000   V021d.CONSUMERINFORMATION
        19        16                   1201.0000   V010a.DEFENSEACTIVITIES
        20        34                   1171.0000   V022e.MORBIDITY
        21        43                   1136.0000   V023i.INFOCITIZENACTIVITIES
        22        31                   1123.0000   V022b.PRIVATELIFE
        23         3                   1063.0000   V018c.CALLTOACTION
        24        13                   1023.0000   V019h.EXTERNALINVESTIGATION
        25         7                    987.0000   V019b.DOUBTINGJOURNALIST
        26        12                    940.0000   V019g.UNCOVERINGOTHER
        27         9                    937.0000   V019d.CRITICISMJOURNALIST
        28        37                    933.0000   V023c.CREDIBILITYOFCITIZENS
        29        40                    723.0000   V023f.EDUCATINGONDUTIESANDRIGHTS
        30        26                    721.0000   V021c.TIPSANDADVICE2
        31        25                    643.0000   V021b.TIPSANDADVICE1
        32        19                    608.0000   V010d.PROGRESSSUCESS
        33        22                    529.0000   V010g.PROMOTIONOFTHECOUNTRY
        34        17                    470.0000   V010b.DEFENSEPOLICIES
        35        28                    450.0000   V021e.CONSUMERADVICE
        36        21                    404.0000   V010f.NATIONALTRIUMPHS
        37        11                    363.0000   V019f.UNCOVERINGJOURNALIST
        38        42                    353.0000   V023h.CITIZENQUESTIONS
        39        23                    295.0000   V010h.PATRIOTISM
        40        44                    274.0000   V023j.SUPPORTOFCITIZENMOVEMENTS
        41        20                    254.0000   V010e.COMPARISONTOOTHERCOUNTRIES
        42        14                    253.0000   V019i.INVESTIGATIVEREPORTING
        43        29                    148.0000   V021f.PERSONALASSISTANCE
        44        15                     88.0000   V019j.CONFLICT
--------------------------------------------------------
Sum (all values):                     73438.0000
``` 
Remove loops     
Arcs to edges [MAX] or [MIN] (in this case, they are equivalent)     
Line values     
```
25. Bidirected Arcs to Edges (MAX) of N24 (44)
==============================================================================
Lowest value of line:               1.00000000
Highest value of line:           3584.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                1.0000]            8      0.8502            8    0.8502
 (                1.0000 ...              399.1111]          787     83.6344          795   84.4846
 (              399.1111 ...              797.2222]           99     10.5207          894   95.0053
 (              797.2222 ...             1195.3333]           26      2.7630          920   97.7683
 (             1195.3333 ...             1593.4444]            9      0.9564          929   98.7248
 (             1593.4444 ...             1991.5556]            8      0.8502          937   99.5749
 (             1991.5556 ...             2389.6667]            2      0.2125          939   99.7875
 (             2389.6667 ...             2787.7778]            1      0.1063          940   99.8937
 (             2787.7778 ...             3185.8889]            0      0.0000          940   99.8937
 (             3185.8889 ...             3584.0000]            1      0.1063          941  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                      941    100.0000
```
Normalize by Max 
```
26. Normalize line values of N25 according to their Max (44)
==============================================================================
Lowest value of line:               0.00027902
Highest value of line:              1.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                0.0003]            8      0.8502            8    0.8502
 (                0.0003 ...                0.1114]          787     83.6344          795   84.4846
 (                0.1114 ...                0.2224]           99     10.5207          894   95.0053
 (                0.2224 ...                0.3335]           26      2.7630          920   97.7683
 (                0.3335 ...                0.4446]            9      0.9564          929   98.7248
 (                0.4446 ...                0.5557]            8      0.8502          937   99.5749
 (                0.5557 ...                0.6668]            2      0.2125          939   99.7875
 (                0.6668 ...                0.7778]            1      0.1063          940   99.8937
 (                0.7778 ...                0.8889]            0      0.0000          940   99.8937
 (                0.8889 ...                1.0000]            1      0.1063          941  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                      941    100.0000
```
Then we should remove some lines with low values. By trying different thresholds, I decided to choose 0.05 (5% of links) -- as in Print, and Online media.      
Remove -- Lines with value -- Lower than 0.05   
```
27. Removed lines with values lower than 0.0500 in N26 (44)
==============================================================================
Lowest value of line:               0.05022321
Highest value of line:              1.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                0.0502]            0      0.0000            0    0.0000
 (                0.0502 ...                0.1558]          206     68.4385          206   68.4385
 (                0.1558 ...                0.2613]           60     19.9336          266   88.3721
 (                0.2613 ...                0.3668]           21      6.9767          287   95.3488
 (                0.3668 ...                0.4723]            5      1.6611          292   97.0100
 (                0.4723 ...                0.5779]            5      1.6611          297   98.6711
 (                0.5779 ...                0.6834]            2      0.6645          299   99.3355
 (                0.6834 ...                0.7889]            1      0.3322          300   99.6678
 (                0.7889 ...                0.8945]            0      0.0000          300   99.6678
 (                0.8945 ...                1.0000]            1      0.3322          301  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                      301    100.0000
```
This network we use for blockmodeling. 

### Blockmodeling indirect      
We use indirect approach.    
```
Cluster -- Create complete cluster 
Operations -- Network + Cluster - Dissimilarity -- Network Based -- d5 - Corrected Euclidean-like dissimilarity   
```   
We choose this dissimilarity as it considers also the values of lines.    
Dendrograms is created:     
d5    
![image](https://github.com/user-attachments/assets/7fc626a6-03bd-4228-bf03-4860832710f9)

Lets have a look at the matrices which are created based on these dendrograms.     
At first, we close clusters in Hierarchies. 
d5:    
![image](https://github.com/user-attachments/assets/b5007d4a-4ba9-4495-be9f-f13f91a30be8)

```
Hierarchy -- Make partition     
Hierarchy -- Make permutation (as we changed the position of cluster with 2 nodes) 
```
Then we need to create network for better visualization:     
Choose network with removed lines at 0.05     
Recode line values (based on the distribution)     
```
Network - Create new network - Transform - Line values - Recode [0.075 0.15 0.2]
```
Frequencies of lines: 
```
          Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                0.0750]           89     29.5681           89   29.5681
 (                0.0750 ...                0.1500]          113     37.5415          202   67.1096
 (                0.1500 ...                0.2000]           39     12.9568          241   80.0664
 (                0.2000 ...                1.0000]           60     19.9336          301  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                      301    100.0000
```
And make matrix for d5 index: 
```     
File -- Network -- Export as Matrix to EPS -- Using Partition and Permutation 
```
![image](https://github.com/user-attachments/assets/7832185c-a2d8-48fa-b7e7-85d4f6814276)

**Check the results:** 
We can optimize partitions with the direct blockmodeling approach:   
* Choose network with removed lines  - 27. TV -- Removed lines with values lower than 0.0500 in N26 (44)    
* Choose partition for d5 - 10. From Hierarchy H7 (44):       
```

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1         9   20.4545         9   20.4545 V018a.JOURNALISTPOINTOFVIEW
         2         2    4.5455        11   25.0000 V018b.INTERPRETATION
         3        13   29.5455        24   54.5455 V018c.CALLTOACTION
         4         7   15.9091        31   70.4545 V019a.INFOJUDICIALPROCESS
         5        13   29.5455        44  100.0000 V019f.UNCOVERINGJOURNALIST
 ----------------------------------------------------------------
       Sum        44  100.0000
```
```
Network> Create Partition> Blockmodeling∗ - Optimize Partition - Structural Equivalence - RUN – Standard
```
Result: 
```
Blockmodeling - Standard Version
==============================================================================
 Working...
   Repetition:     1,        Error=   136.000
 
 Time spent:  0:00:00

------------------------------------------------------------------------------
Blockmodeling using network: 27. TV -- Removed lines with values lower than 0.0500 in N26 (44)
------------------------------------------------------------------------------
Model2 description: Structural Equivalence
------------------------------------------------------------------------------

Image matrix definition:

                   1                2                3                4                5
----------------------------------------------------------------------------------------
 1:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 2:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 3:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 4:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 5:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]

Image matrix penalties:

                   1                2                3                4                5
----------------------------------------------------------------------------------------
 1:                1                1                1                1                1
 2:                1                1                1                1                1
 3:                1                1                1                1                1
 4:                1                1                1                1                1
 5:                1                1                1                1                1


Initial Image Matrix: 

         1   2   3   4   5
     1  com com com com  - 
     2  com com com com  - 
     3  com com  -   -   - 
     4  com com  -  com  - 
     5   -   -   -   -   - 


Initial Error Matrix: 

           1    2    3    4    5
     1     0    0   41    0    4
     2     0    0    0    0   10
     3    41    0   10   15    9
     4     0    0   15    0    2
     5     4   10    9    2    2

Initial error = 174.000


Final Image Matrix: 

         1   2   3   4   5
     1  com com com com  - 
     2  com  -  com com com
     3  com com  -   -   - 
     4  com com  -  com  - 
     5   -  com  -   -   - 


Final Error Matrix: 

           1    2    3    4    5
     1     0    0   16    0   13
     2     0    0    0    0    7
     3    16    0   10   10    9
     4     0    0   10    0    7
     5    13    7    9    7    2

Final error = 136.000
```
By default, Pajek does not take into consideration line values.     
```
11. Optimized BlockModel [Structural Equivalence] of N27 using C10 [1] (44)
==============================================================================
Dimension: 44
The lowest value:  1
The highest value: 5

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1        10   22.7273        10   22.7273 V018a.JOURNALISTPOINTOFVIEW
         2         1    2.2727        11   25.0000 V018d.QUALIFYINGADJECTIVES
         3        10   22.7273        21   47.7273 V018c.CALLTOACTION
         4         7   15.9091        28   63.6364 V019c.DOUBTINGOTHER
         5        16   36.3636        44  100.0000 V019f.UNCOVERINGJOURNALIST
 ----------------------------------------------------------------
       Sum        44  100.0000
```

Now we need to compare the obtained partitions - initial and done by the model:     
* Select Initial partition (from hierarchy)      
* Select New partition (Optimized)     
```
Partitions> Info> Cramer’s V, Rajski, Adjusted Rand Index
```
Result: 
```
Cramer's V, Rajski, Adjusted Rand Index
==============================================================================
Rows:    10. From Hierarchy H7 (44)
Columns: 11. Optimized BlockModel [Structural Equivalence] of N27 using C10 [1] (44)

Crosstabs

          |         1         2         3         4         5|      Total
-------------------------------------------------------------------------
         1|         8         0         0         1         0|          9
         2|         1         1         0         0         0|          2
         3|         0         0        10         0         3|         13
         4|         1         0         0         6         0|          7
         5|         0         0         0         0        13|         13
-------------------------------------------------------------------------
     Total|        10         1        10         7        16|         44


Warning: 25 cells (100.00%) have expected frequencies less than 5!
         The minimum expected cell frequency is 0.05!
---------------------------------------------------------------------
Chi-Square: 116.64240363
Cramer's V: 0.81408902
--------------------------------
Rajski(C1 <-> C2): 0.60477350
Rajski(C1 -> C2): 0.76918064
Rajski(C1 <- C2): 0.73886518
--------------------------------
Adjusted Rand Index: 0.68574551
--------------------------------
```
Lets draw matrix using d5 index and optimized partition:     
* Choose partition Optimized 
* Partition - Make Permutation 
* Network with recoded line values 

![image](https://github.com/user-attachments/assets/b46dfefd-6317-473e-950a-6faa81c3cb69)

### Results 
Optimized partition 

```
take a partition (clustering) C1 and transform it into a hierarchy
Partition/Make hierarchy [yes, no]
open the hierarchy (double click on the field) and using Edit/Push Up/Down change the order of clusters. Using Edit/Change type make a new partition and permutation
Hierarchy/Make partition
Hierarchy/Make permutation
create a matrix display of the network using partition and permutation.
```
Picture is here: 
![image](https://github.com/user-attachments/assets/09945ba0-4758-4038-81b0-165e76a8a0b6)

![TV1_Matrix_d5_optimized_reordered_color](https://github.com/user-attachments/assets/0fbbd28c-8e33-429b-86e9-a6765d9d9034)
