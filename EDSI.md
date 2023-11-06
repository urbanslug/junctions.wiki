Elastic Degenerate String Intersection, or EDSI for short, is a true or false check on whether 2 ED-strings share a an non-empty intersection.

This can be done in two modes:
 - `naive` 
 - `improved` 

### naive 
Works in quadratic time and checks for the intersection by 
checking at the base level and improved

### improved
Favorable when $N >> m$. 
It uses a generalized suffix trees to improve the speed of checking for the non empty intersection and speeding up the computation if .


#### Optimization
Within the improved, junctions applies a speedup idea borrowed from banded alignment where it does not compare sets that are not reachable. This means in sets where the intersection lies around the center diagonal we have linear time solutions for finding the intersection.


Example 
```
junctions intersect -v 2 -a 2 -- test_data/extra/wz1.eds test_data/extra/wz2.eds 
```
