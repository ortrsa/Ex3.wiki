#### in this Wiki page we will see the difference in running time between Ex3(python), Ex2(java), and networkX(package in python).  
##### be aware that the shortest paths are different in every graph so the results are not linear.



##### in every graph, the axis x represents time by sec and axis y represents the JSON file that the graph was tested on (by node size).


**method:** `connected_component(3)`  

|              | 30000_240000  | 20000_160000  | 10000_80000  | 1000_8000  | 100_800  | 10_80  |
| -------------|:-----:|:-----:|:-----:|:-----:|:-------------:| :-----:|
| **Ex3**      | 0.2943 | 0.1819 | 0.0736 | 0.0057 |  0.0005 | 0.0000 |
| **Ex2**      | 0.2075 | 0.0823 | 0.0332 | 0.0023 | 0.0001 | 0.0000 |





![connected_component](https://github.com/ortrsa/Ex3/blob/master/img/connected%20component%201.png)

**method:** `connected_components`  

|              | 30000_240000  | 20000_160000  | 10000_80000  | 1000_8000  | 100_800  | 10_80  |
| -------------|:-----:|:-----:|:-----:|:-----:|:-------------:| :-----:|
| **Ex3**      | 3.0633 | 1.1197 | 0.2271 | 0.0084 | 0.0009 | 0.0000 |
| **Ex2**      | 1.2816 | 0.5656 | 0.1146 | 0.0051 | 0.0022 | 0.0000 |
| **networkX** | 0.0000 | 0.0536 | 0.0356 | 0.0151 | 0.0035 | 0.0001 |

[1.0967254638671875e-05, 0.05384206771850586, 0.03566598892211914, 0.015167951583862305, 0.0035271644592285156, 0.0001850128173828125]

![connected_components](https://github.com/ortrsa/Ex3/blob/master/img/connected%20components%201.png?raw=true)


**method:** `shortest_path(1 to 2)`  

|              | 30000_240000  | 20000_160000  | 10000_80000  | 1000_8000  | 100_800  | 10_80  |
| -------------|:-----:|:-----:|:-----:|:-----:|:-------------:| :-----:|
| **Ex3**      | 0.2264 | 0.6534 | 0.2746 | 0.0136 | 0.0017 | 0.0000 |
| **Ex2**      | 0.0465 | 0.0664 | 0.0297 | 0.0028 | 0.0003 | 0.0000 |
| **networkX** | 0.0446 | 0.1484 | 0.0780 | 0.0047 | 0.0004 | 0.0000 |

![shortest_path](https://github.com/ortrsa/Ex3/blob/master/img/shortest%20path%201.png?raw=true)
 
