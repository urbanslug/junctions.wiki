A true or false check on whether 2 ED-strings share a an non empty intersection in their language or not.
Does not compare sets that are not reachable

Can be done in two modes `naive` and `improved` with the naive checking at the base level and improved using suffix trees to
improve the speed of checking for the non empty intersection and speeding up the computation if $N >> m$.z


Example 
```
junctions intersect -v 2 -a 2 -- test_data/extra/wz1.eds test_data/extra/wz2.eds 
```