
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
 


 