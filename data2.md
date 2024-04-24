# Data on 37 countries and 4 media types     

Based on the information from the file `JRP base 16.03.2024`, we now need to create **2-mode networks of Observations x Roles Indicators** to **37 countries** and **4 media types**.        

The general number of observations is 148,474, and it varies according to different countries. Number of roles indicators is 44 (it was decreased in comparison with the original data). In the file:     
* _No._ is Observation number 
* _V03COUNTRY_ is the code for the country (there are 55 codes, but some of them have 0 values)        
* _V04MEDIUM_ is the code for the media type      

We need to create 2-mode networks, where:      
* for **vertices** we should make a column listing all the vertices of N observations for a country followed (mode 1) by 44 role indicators (mode 2). In the `net` file, we need to specify this info starting with `* Vertices` and then write a number of all nodes we have (mode 1 = N + mode 2 = 44), and number of nodes in mode 1 (=N).        
* for **links** we create two columns of relations between the nodes in the first mode (observations) and second (roles indicators). These would be "links". In the `net` file, we need to specify this info starting with `* Arcs`. 

Renamed 2-mode networks (37 + 4) are stored at: `C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\ANR-Lab General\Projects\Журналисты\Analysis\Анализ Часть 2`