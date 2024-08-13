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

### Blockmodeling     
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



