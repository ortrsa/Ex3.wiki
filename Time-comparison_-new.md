#### in this Wiki page we will see the difference in running time between Ex3(python), Ex2(java), and networkX(package in python).  
##### be aware that the shortest paths are different in every graph so the results are not linear.



##### in every graph, the axis x represents time by sec and axis y represents the JSON file that the graph was tested on (by node size).


**method:** `connected_component(3)`  

|              | 30000_240000  | 20000_160000  | 10000_80000  | 1000_8000  | 100_800  | 10_80  |
| -------------|:-----:|:-----:|:-----:|:-----:|:-------------:| :-----:|
| **Ex3**      | 0.291 | 0.171 | 0.076 | 0.004 | 0.0003 | 0.0004 |
| **Ex2**      | 0.244 | 0.136 | 0.056 | 0.006 | 0.0002 | 0.0004 |
| **networkX** | 0.313 | 0.177 | 0.093 | 0.006 | 0.0007 | 0.0007 |

![connected_component](https://raw.githubusercontent.com/ortrsa/Ex3/master/img/connected%20component%201%20.png)

**method:** `connected_components`  

|              | 30000_240000  | 20000_160000  | 10000_80000  | 1000_8000  | 100_800  | 10_80  |
| -------------|:-----:|:-----:|:-----:|:-----:|:-------------:| :-----:|
| **Ex3**      | 4.231 | 1.435 | 0.531 | 0.005 | 0.001 | 0.001 |
| **Ex2**      | 1.347 | 0.784 | 0.290 | 0.009 | 0.0009 | 0.0004 |
| **networkX** | 0.34 | 0.201 | 0.098 | 0.007 | 0.001 | 0.0000 |

![connected_components](https://raw.githubusercontent.com/ortrsa/Ex3/master/img/connected%20components%201%20.png)

**method:** `shortest_path(1 to 2)`  

|              | 30000_240000  | 20000_160000  | 10000_80000  | 1000_8000  | 100_800  | 10_80  |
| -------------|:-----:|:-----:|:-----:|:-----:|:-------------:| :-----:|
| **Ex3**      | 0.451 | 0.141 | 0.321 | 0.003 | 0.0001 | 0.000 |
| **Ex2**      | 0.135 | 0.051 | 0.045 | 0.001 | 0.001 | 0.0000 |
| **networkX** | 0.149 | 0.029 | 0.042 | 0.001 | 0.0000 | 0.0000 |

![shortest_path](https://raw.githubusercontent.com/ortrsa/Ex3/master/img/shortest%20path%201%20.png)
 
