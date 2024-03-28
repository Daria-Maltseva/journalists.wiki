# Original data 
The research on journalists' roles distribution in different countries, based on the content-analysis of the news entities (print, video, audio) in media sources (which we will call "observations").       
The source file is called `JRP Content Analysis CONSOLIDATED FINAL for DM`. We also have a coding book `Проект JRP 2 волна Кодировочная книга RUS`".    
We have selected the following measured variables, out of which the networks can be constructed: 

### Topics     
`V010 ТЕМА НОВОСТИ (STORYTOPIC):` 1 - 24 indicators           

### Types of sources 
The following 19 indicators:   
`V013 КОЛИЧЕСТВО ИСТОЧНИКОВ`: (V013a  -- V013o) - 15 types of sources      
`V014 РАЗНООБРАЗИЕ ИСТОЧНИКОВ (DIVERSITY OF SOURCES)`    
`V015 РАЗНООБРАЗИЕ ТОЧЕК ЗРЕНИЯ (DIVERSITY OF POINTS OF VIEW)`    
`V016 ИСПОЛЬЗОВАНИЕ ЭКСПЕРТНОГО ИСТОЧНИКА (EXPERT SOURCE USE)`    
`V017 ИСТОЧНИК-СВИДЕТЕЛЬ (WITNESS SOURCE)`    
But probably, we should not take all of them.     

### Six journalistic roles and their indicators   
`V018a -- V023j`     
These are 6 roles, which are connected to their indicators. 

# Creation of networks    
### Preparation 
We can look at these data as a two-mode affiliation network, where Mode 1 consists of news in column, and Mode 2 -- of measured indicators in a row, and the relations between them are shown in matrix. We manually created the following files in csv format:   
* JRP Content Analysis CONSOLIDATED FINAL_jour1 (topics)     
* JRP Content Analysis CONSOLIDATED FINAL_jour2 (types of sources) 
* JRP Content Analysis CONSOLIDATED FINAL_jour3 (journalistic roles) 
We added the ordinal number of the nodes in the first column and row.      

Then we should create 2 subsets: 
* vertices 
* links 

For **vertices**:     
we make a column listing all the vertices, starting from 148474 observations, followed by indicators (as we have different number of them). In the `net` file, we need to specify this info starting with `* Vertices` and then write a number of all nodes we have (mode 1 + mode 2), and number of nodes in mode 1.        
For **links**: 
we create two columns of relations between the nodes in the first mode (observations) and second (indicators). These would be "edges". In the `net` file, we need to specify this info starting with `* Arcs`. 

### 2-mode networks 
I asked Vasilisa Vashchenko to create networks out of these files. She used the code that I need to write here:     
```
Code for networks creation
```
As a result, we got the following networks: 
* jour1.net (topics) 
* jour2.net (sources) 
* jour3.net (roles) 
Some analysis can be already done by observing and visualizing these 2-mode networks.     

### Network multiplication 
The idea of the analysis would imply that we create 1-mode networks of co-occurence of topics, sources, and roles. For this, we create a transposed 2-mode network, and then multiply it with the original networks in the following way (O means observations): 
* (OT)T x OT = TO x OT = TT 
* (OS)T x OS = SO x OS = SS
* (OR)T x OR = RO x OR = RR 
We can think of creating some other derived networks, such as TS, RT, etc. 
 
### Final networks 
Our final networks for the analysis would be:       
**2-mode**       
* jour1.net (topics)    
* jour2.net (sources)    
* jour3.net (roles)        

**1-mode**      
* TT.net 
* SS.net 
* RR.net  

# Data on 37 countries and 4 media types     

Based on the information from the file `JRP base 16.03.2024`, we now need to create **2-mode networks of Observations x Roles Indicators** to **37 countries** and **4 media types**.        

The general number of observations is 148,474, and it varies according to different countries. Number of roles indicators is 44 (it was decreased in comparison with the original data). In the file:     
* _No._ is Observation number 
* _V03COUNTRY_ is the code for the country (there are 55 codes, but some of them have 0 values)        
* _V04MEDIUM_ is the code for the media type      

We need to create 2-mode networks, where:      
* for **vertices** we should make a column listing all the vertices of N observations for a country followed (mode 1) by 44 role indicators (mode 2). In the `net` file, we need to specify this info starting with `* Vertices` and then write a number of all nodes we have (mode 1 = N + mode 2 = 44), and number of nodes in mode 1 (=N).        
* for **links** we create two columns of relations between the nodes in the first mode (observations) and second (roles indicators). These would be "links". In the `net` file, we need to specify this info starting with `* Arcs`. 