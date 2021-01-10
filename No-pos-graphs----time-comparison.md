example of time comparison output with Ex3 and networkX:
```
/usr/local/bin/python3.8 /Users/ortrabelsi/PycharmProjects/Ex3/src/correctness.py
---- G_30000_240000_0.json ----
-- connected_component(3) --
Ex3, len of connected component to 3 29971  time:  0.20808815956115723
nx,  len of connected component to 3 29971  time:  0.2651998996734619
-- connected_components() --
Ex3, len of connected components 30  time:  3.089254856109619
nx,  len of connected components 30  time:  0.2556149959564209
-- shortest path() --
Ex3, shortest path  (94.8635673175669, [1, 4770, 8745, 12225, 21605, 11724, 4081, 17073, 2])  time:  0.45046091079711914
nx,  shortest path  (94.8635673175669, [1, 4770, 8745, 12225, 21605, 11724, 4081, 17073, 2])  time:  0.060363054275512695

---- G_20000_160000_0.json ----
-- connected_component(3) --
Ex3, len of connected component to 3 19985  time:  0.18180298805236816
nx,  len of connected component to 3 19985  time:  0.23747777938842773
-- connected_components() --
Ex3, len of connected components 16  time:  1.53684401512146
nx,  len of connected components 16  time:  0.21087217330932617
-- shortest path() --
Ex3, shortest path  (107.15248608926133, [1, 1465, 6866, 7843, 5559, 17199, 2704, 8864, 2])  time:  0.1510779857635498
nx,  shortest path  (107.15248608926133, [1, 1465, 6866, 7843, 5559, 17199, 2704, 8864, 2])  time:  0.0344240665435791

---- G_10000_80000_0.json ----
-- connected_component(3) --
Ex3, len of connected component to 3 9989  time:  0.07918477058410645
nx,  len of connected component to 3 9989  time:  0.09778213500976562
-- connected_components() --
Ex3, len of connected components 12  time:  0.5228872299194336
nx,  len of connected components 12  time:  0.11763787269592285
-- shortest path() --
Ex3, shortest path  (90.11393018129378, [1, 3224, 5265, 7194, 3059, 8164, 317, 9154, 5922, 1818, 2143, 2])  time:  0.40206408500671387
nx,  shortest path  (90.11393018129378, [1, 3224, 5265, 7194, 3059, 8164, 317, 9154, 5922, 1818, 2143, 2])  time:  0.08945584297180176

---- G_1000_8000_0.json ----
-- connected_component(3) --
Ex3, len of connected component to 3 1000  time:  0.0066509246826171875
nx,  len of connected component to 3 1000  time:  0.010272979736328125
-- connected_components() --
Ex3, len of connected components 1  time:  0.006632328033447266
nx,  len of connected components 1  time:  0.01058506965637207
-- shortest path() --
Ex3, shortest path  (58.34556370417333, [1, 453, 760, 623, 562, 339, 2])  time:  0.0046651363372802734
nx,  shortest path  (58.34556370417333, [1, 453, 760, 623, 562, 339, 2])  time:  0.00146484375

---- G_100_800_0.json ----
-- connected_component(3) --
Ex3, len of connected component to 3 100  time:  0.0006289482116699219
nx,  len of connected component to 3 100  time:  0.0009520053863525391
-- connected_components() --
Ex3, len of connected components 1  time:  0.0009911060333251953
nx,  len of connected components 1  time:  0.0023012161254882812
-- shortest path() --
Ex3, shortest path  (58.42657638538704, [1, 80, 77, 94, 11, 2])  time:  0.0014450550079345703
nx,  shortest path  (58.42657638538704, [1, 80, 77, 94, 11, 2])  time:  0.0005259513854980469

---- G_10_80_0.json ----
-- connected_component(3) --
Ex3, len of connected component to 3 10  time:  7.390975952148438e-05
nx,  len of connected component to 3 10  time:  0.00011920928955078125
-- connected_components() --
Ex3, len of connected components 1  time:  9.274482727050781e-05
nx,  len of connected components 1  time:  0.00010085105895996094
-- shortest path() --
Ex3, shortest path  (37.59754723570406, [1, 6, 2])  time:  0.00019311904907226562
nx,  shortest path  (37.59754723570406, [1, 6, 2])  time:  5.626678466796875e-05


Process finished with exit code 0
```