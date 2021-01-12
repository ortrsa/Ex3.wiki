### in this page we will see that all the result are the same in all cases:
**correctness check output with Ex3 and networkX:**

```
---- ../tests/G_30000_240000_1.json ----
-- connected_component(3) --
Ex3, len of connected component to 3 29979  
  
-- connected_components() --
Ex3, len of connected components 22
nx,  len of connected components 22
-- shortest path() --
Ex3, shortest path  (100.80425404028341, [1, 5818, 3483, 28684, 28094, 29011, 27505, 18870, 3838, 2])
nx,  shortest path                       [1, 5818, 3483, 28684, 28094, 29011, 27505, 18870, 3838, 2]

---- ../tests/G_20000_160000_1.json ----
-- connected_component(3) --
Ex3, len of connected component to 3 19989

-- connected_components() --
Ex3, len of connected components 12
nx,  len of connected components 12
-- shortest path() --
Ex3, shortest path  (96.8747528433718, [1, 7304, 17717, 15400, 3637, 19676, 2])
nx,  shortest path                     [1, 7304, 17717, 15400, 3637, 19676, 2]

---- ../tests/G_10000_80000_1.json ----
-- connected_component(3) --
Ex3, len of connected component to 3 9996

-- connected_components() --
Ex3, len of connected components 5
nx,  len of connected components 5
-- shortest path() --
Ex3, shortest path  (103.07358586007028, [1, 9875, 5918, 552, 6916, 5581, 2])
nx,  shortest path                       [1, 9875, 5918, 552, 6916, 5581, 2]  

---- ../tests/G_1000_8000_1.json ----
-- connected_component(3) --
Ex3, len of connected component to 3 999

-- connected_components() --
Ex3, len of connected components 2
nx,  len of connected components 2
-- shortest path() --
Ex3, shortest path  (95.97862788573778, [1, 897, 120, 524, 2])
nx,  shortest path                     [1, 897, 120, 524, 2])

---- ../tests/G_100_800_1.json ----
-- connected_component(3) --
Ex3, len of connected component to 3 100


-- connected_components() --
Ex3, len of connected components 1
nx,  len of connected components 1
-- shortest path() --
Ex3, shortest path  (61.14560612185276, [1, 23, 37, 84, 83, 8, 34, 35, 2]) 
nx,  shortest path                      [1, 23, 37, 84, 83, 8, 34, 35, 2]  

---- ../tests/G_10_80_1.json ----
-- connected_component(3) --
Ex3, len of connected component to 3 10 

-- connected_components() --
Ex3, len of connected components 1
nx,  len of connected components 1   
-- shortest path() --
Ex3, shortest path  (44.21997934239491, [1, 7, 5, 3, 2])
nx,  shortest path                      [1, 7, 5, 3, 2])

Process finished with exit code 0
```

**Ex2 output:**
```sh
---G_30000_240000_1.jsonEx2---
len of connected component to 3: 29979
len of connected components: 22
shortest path: [1, 5818, 3483, 28684, 28094, 29011, 27505, 18870, 3838, 2]

---G_20000_160000_1.jsonEx2---
len of connected component to 3: 19989
len of connected components: 12
shortest path: [1, 7304, 17717, 15400, 3637, 19676, 2]

---G_10000_80000_1.jsonEx2---
len of connected component to 3: 9996
len of connected components: 5
shortest path: [1, 9875, 5918, 552, 6916, 5581, 2]

---G_1000_8000_1.jsonEx2---
len of connected component to 3: 999
len of connected components: 2
shortest path: [1, 897, 120, 524, 2]

---G_100_800_1.jsonEx2---
len of connected component to 3: 100
len of connected components: 1
shortest path: [1, 23, 37, 84, 83, 8, 34, 35, 2]

---G_10_80_1.jsonEx2---
len of connected component to 3: 10
len of connected components: 1
shortest path: [1, 7, 5, 3, 2]


Process finished with exit code 0
```