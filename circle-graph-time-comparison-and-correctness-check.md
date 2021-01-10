example of correctness check and time comparison output with Ex3 and networkX:

```
---- ../tests/G_30000_240000_1.json ----
-- connected_component(3) --
Ex3, len of connected component to 3 29979  time:  0.27703404426574707
nx,  len of connected component to 3 29979  time:  0.29482007026672363
-- connected_components() --
Ex3, len of connected components 22  time:  3.0039308071136475
nx,  len of connected components 22  time:  0.28513193130493164
-- shortest path() --
Ex3, shortest path  (100.80425404028341, [1, 5818, 3483, 28684, 28094, 29011, 27505, 18870, 3838, 2])  time:  0.21238088607788086
nx,  shortest path  (100.80425404028341, [1, 5818, 3483, 28684, 28094, 29011, 27505, 18870, 3838, 2])  time:  0.04545402526855469

---- ../tests/G_20000_160000_1.json ----
-- connected_component(3) --
Ex3, len of connected component to 3 19989  time:  0.16966986656188965
nx,  len of connected component to 3 19989  time:  0.20057082176208496
-- connected_components() --
Ex3, len of connected components 12  time:  1.0882320404052734
nx,  len of connected components 12  time:  0.17978382110595703
-- shortest path() --
Ex3, shortest path  (96.8747528433718, [1, 7304, 17717, 15400, 3637, 19676, 2])  time:  0.6047251224517822
nx,  shortest path  (96.8747528433718, [1, 7304, 17717, 15400, 3637, 19676, 2])  time:  0.07971882820129395

---- ../tests/G_10000_80000_1.json ----
-- connected_component(3) --
Ex3, len of connected component to 3 9996  time:  0.07741785049438477
nx,  len of connected component to 3 9996  time:  0.08898186683654785
-- connected_components() --
Ex3, len of connected components 5  time:  0.21221089363098145
nx,  len of connected components 5  time:  0.08386802673339844
-- shortest path() --
Ex3, shortest path  (103.07358586007028, [1, 9875, 5918, 552, 6916, 5581, 2])  time:  0.25794196128845215
nx,  shortest path  (103.07358586007028, [1, 9875, 5918, 552, 6916, 5581, 2])  time:  0.07567405700683594

---- ../tests/G_1000_8000_1.json ----
-- connected_component(3) --
Ex3, len of connected component to 3 999  time:  0.006707906723022461
nx,  len of connected component to 3 999  time:  0.010174036026000977
-- connected_components() --
Ex3, len of connected components 2  time:  0.009486913681030273
nx,  len of connected components 2  time:  0.00998234748840332
-- shortest path() --
Ex3, shortest path  (95.97862788573778, [1, 897, 120, 524, 2])  time:  0.012513875961303711
nx,  shortest path  (95.97862788573778, [1, 897, 120, 524, 2])  time:  0.0033240318298339844

---- ../tests/G_100_800_1.json ----
-- connected_component(3) --
Ex3, len of connected component to 3 100  time:  0.0005490779876708984
nx,  len of connected component to 3 100  time:  0.0008220672607421875
-- connected_components() --
Ex3, len of connected components 1  time:  0.001007080078125
nx,  len of connected components 1  time:  0.0020551681518554688
-- shortest path() --
Ex3, shortest path  (61.14560612185276, [1, 23, 37, 84, 83, 8, 34, 35, 2])  time:  0.001741170883178711
nx,  shortest path  (61.14560612185276, [1, 23, 37, 84, 83, 8, 34, 35, 2])  time:  0.0005221366882324219

---- ../tests/G_10_80_1.json ----
-- connected_component(3) --
Ex3, len of connected component to 3 10  time:  5.602836608886719e-05
nx,  len of connected component to 3 10  time:  9.512901306152344e-05
-- connected_components() --
Ex3, len of connected components 1  time:  7.414817810058594e-05
nx,  len of connected components 1  time:  9.107589721679688e-05
-- shortest path() --
Ex3, shortest path  (44.21997934239491, [1, 7, 5, 3, 2])  time:  0.000164031982421875
nx,  shortest path  (44.21997934239491, [1, 7, 5, 3, 2])  time:  4.482269287109375e-05


Process finished with exit code 0
```