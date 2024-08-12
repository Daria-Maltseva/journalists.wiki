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
Line weights 
```
==============================================================================
1. C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\ANR-Lab General\Projects\Журналисты\Networks\Networks 2\1-mode\1-mode_Media sources\1-mode_Media sources\01_print.net (44)
==============================================================================
Lowest value of line:               1.00000000
Highest value of line:          17756.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                1.0000]            6      0.3102            6    0.3102
 (                1.0000 ...             1973.7778]         1865     96.4323         1871   96.7425
 (             1973.7778 ...             3946.5556]           39      2.0165         1910   98.7590
 (             3946.5556 ...             5919.3333]           16      0.8273         1926   99.5863
 (             5919.3333 ...             7892.1111]            2      0.1034         1928   99.6898
 (             7892.1111 ...             9864.8889]            4      0.2068         1932   99.8966
 (             9864.8889 ...            11837.6667]            0      0.0000         1932   99.8966
 (            11837.6667 ...            13810.4444]            0      0.0000         1932   99.8966
 (            13810.4444 ...            15783.2222]            1      0.0517         1933   99.9483
 (            15783.2222 ...            17756.0000]            1      0.0517         1934  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                     1934    100.0000
```
We tried with Recode line weights from 1 to 4: 
```
==============================================================================
2. Recoded N1 [#4] (44)
==============================================================================
Lowest value of line:               1.00000000
Highest value of line:              4.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                1.0000]            6      0.3102            6    0.3102
 (                1.0000 ...                2.0000]         1920     99.2761         1926   99.5863
 (                2.0000 ...                3.0000]            6      0.3102         1932   99.8966
 (                3.0000 ...                4.0000]            2      0.1034         1934  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                     1934    100.0000
```
Normalize by maximum: 
```
==============================================================================
4. Normalize line values of N1 according to their Max (44)
==============================================================================
Lowest value of line:               0.00005632
Highest value of line:              1.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                0.0001]            6      0.3102            6    0.3102
 (                0.0001 ...                0.1112]         1865     96.4323         1871   96.7425
 (                0.1112 ...                0.2223]           39      2.0165         1910   98.7590
 (                0.2223 ...                0.3334]           16      0.8273         1926   99.5863
 (                0.3334 ...                0.4445]            2      0.1034         1928   99.6898
 (                0.4445 ...                0.5556]            4      0.2068         1932   99.8966
 (                0.5556 ...                0.6667]            0      0.0000         1932   99.8966
 (                0.6667 ...                0.7778]            0      0.0000         1932   99.8966
 (                0.7778 ...                0.8889]            1      0.0517         1933   99.9483
 (                0.8889 ...                1.0000]            1      0.0517         1934  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                     1934    100.0000
```


