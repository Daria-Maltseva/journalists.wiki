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
### Results 
Indirect blockmodeling:     
`01_Matrix d5_2.eps` --> `01_Matrix_D5_color.png`    
![01_Matrix_D5_color](https://github.com/user-attachments/assets/58d147aa-2171-430c-ab6e-fcc6d8cda3d2)

`01_Matrix_d6` --> `01_Matrix_D6_color.png`
![01_Matrix_D6_color](https://github.com/user-attachments/assets/7f822802-5be9-4242-9b69-2263a5e2187b)

