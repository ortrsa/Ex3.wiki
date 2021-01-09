
### in this Wiki page we will compeer our project result with networkX package and [Ex2](https://github.com/ortrsa/Ex2).
#### lat's see the result from each graph:

**graph - "G_30000_240000_0.json":**  

**method:** `shortest_path(1,986)`(from 1 to 986)

**output:**  
```sh
Ex3 = [1, 4770, 12066, 28849, 29643, 7353, 29624, 23429, 16453, 5926, 986]   
Ex2 = [1, 4770, 12066, 28849, 29643, 7353, 29624, 23429, 16453, 5926, 986]  
NX = [1, 4770, 12066, 28849, 29643, 7353, 29624, 23429, 16453, 5926, 986]
```  
  

**method:** `connected_components()`(return the number of connected components in the graph)  

**output:**  
```sh
Ex3 = [{29111}, {19074}, {20356}, {1109}... (the length of this list is 30)   
Ex2 = [{29111}, {19074}, {20356}, {1109}... (the length of this list is 30)    
NX  = [{29111}, {19074}, {20356}, {1109}... (the length of this list is 30)
```  

**method:** `connected_component(387)`(return the connected component that contain 387)

**output:**  
```sh
Ex3 = [378]   
Ex2 = [378]    
NX  = [{378}]
```  

**graph - "G_20000_160000_0.json":**  

**method:** `shortest_path(1,2)`(from 1 to 2)

**output:**  
```sh
Ex3 = [1, 1465, 6866, 7843, 5559, 17199, 2704, 8864, 2]   
Ex2 = [1, 1465, 6866, 7843, 5559, 17199, 2704, 8864, 2]  
NX = [1, 1465, 6866, 7843, 5559, 17199, 2704, 8864, 2]
```  
  

**method:** `connected_components()`(return the number of connected components in the graph)  

**output:**  
```sh
Ex3 = [{10722}, {14272}, {11636}, {4518}... (the length of this list is 16)   
Ex2 = [{10722}, {14272}, {11636}, {4518}... (the length of this list is 16)    
NX  = [{10722}, {14272}, {11636}, {4518}... (the length of this list is 16)
```  

**method:** `connected_component(1209)`(return the connected component that contain 1209)

**output:**  
```sh
Ex3 = [1209]   
Ex2 = [1209]    
NX  = [{1209}]
``` 

**graph - "G_10000_80000_0.json":**  

**method:** `shortest_path(1,2)`(from 1 to 2)

**output:**  
```sh
Ex3 = [1, 3224, 5265, 7194, 3059, 8164, 317, 9154, 5922, 1818, 2143, 2]   
Ex2 = [1, 3224, 5265, 7194, 3059, 8164, 317, 9154, 5922, 1818, 2143, 2]  
NX = [1, 3224, 5265, 7194, 3059, 8164, 317, 9154, 5922, 1818, 2143, 2]
```  
  

**method:** `connected_components()`(return the number of connected components in the graph)  

**output:**  
```sh
Ex3 = [{3457}, {71}, {4147}, {1628}... (the length of this list is 12)   
Ex2 = [{3457}, {71}, {4147}, {1628}... (the length of this list is 12)    
NX  = [{3457}, {71}, {4147}, {1628}... (the length of this list is 12)
```  

**method:** `connected_component(71)`(return the connected component that contain 71)

**output:**  
```sh
Ex3 = [71]   
Ex2 = [71]    
NX  = [{71}]
``` 


 