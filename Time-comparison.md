#### in this Wiki page we will see the difference in running time between Ex3(python), Ex2(java), and networkX(package in python).  
##### be aware that the shortest paths are different in every graph so the results are not linear.



##### in every graph, the axis x represents time by sec and axis y represents the JSON file that the graph was tested on (by node size).


**method:** `connected_component`  
**time:**
|              | 30000_240000  | 20000_160000  | 30000_240000  | 20000_160000  | 30000_240000  | 20000_160000  |
| -------------|:-------------:|:-----:|:-------------:| :-----:|:-------------:| :-----:|
| **Ex3**      | 0.291 | 0.171 | 0.076 | 0.004 | 0.0003 | 0.0004 |
| **Ex2**      | 0.291 | 0.171 | 0.076 | 0.004 | 0.0003 | 0.0004 |
| **networkX** | 0.291 | 0.171 | 0.076 | 0.004 | 0.0003 | 0.0004 |

![connected_component](https://raw.githubusercontent.com/ortrsa/Ex3/master/img/connected_component.png)
 
