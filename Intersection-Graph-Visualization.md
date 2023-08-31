# Understanding the dot format visualized intersection graph

To understand nodes in the intersection graph:
 - start ($q_{0}$) and accept nodes ($q_{a}$) are shown in green
 - explicit-explicit nodes in blue
 - explicit-implicit (or implicit-explicit) nodes in orange
 - implicit-implicit nodes in red

Each node has a node id value and a pair of values that show where the node exists within $N_{1}$ and $N_{2}$

# Details

The intersection graph has $N_{1}$ by $N_{2}$ vertices.  
However, for the sake of practicality to account for the extra start (or end node) at the end of the compacted NFAs
we in fact have $N_{1}+1$ by $N_{2}+1$ vertices. 
Moreover, epsilons are counted as characters in $N$ which allows us to know whether an edge/match was made 
with an actual string on an epsilon string.

Characters in each ED-string can be uniquely identified as either $l \in [0, N_{1})$ or $k \in [0, N_{2})$.
Therefore, each node in the intersection graph is assigned an id (or index) between $[0, N_{1}+1 \cdot N_{2}+1]$ 
computed by $(l * (N_{2} + 1)) + k$.  

Ideally, 
assume we have two sets in each ED-string where each set has the same single string of length $s$ 
that therefore matches the other, we have a match starting at a character $l \in [0, N_{1}]$  and $k \in [0, N_{2}]$ of length $s$.
The index of the start node would be $(l * (N_{2} + 1)) + k$ and the index of the stop node would be $((l+s) * (N_{2} + 1)) + (k+s)$.

In the more likely case, where a set has multiple strings,
if a **match start** is explicit then 
the start node in the intersection graph will be
 the left explicit node bordering the set shown in black in the figure 1 below. From this, it follows that if a **match end** is explicit the stop node is going to be associated with the right explicit node bordering the set.

In the simplest case: if a match start (or stop) is implicit then $l$ is the index of the character in the ED-string.

In the compacted NFA we (conceptually) give each explicit node an id value of the first character in $N$ of the set to the right of it
this carries on until the explicit node whose id is the value of $N+1$

![image](https://github.com/urbanslug/junctions/assets/4144645/d346a719-e2a5-425f-a221-3fa2908842ea)

*Figure 1: A compacted NFA.*

In Figure 1 set $1$, as far as the compacted NFA is concerned a match starting at $l$ is the same as a match starting at position $l'$


## Example

![image](https://github.com/urbanslug/junctions/assets/4144645/e08acf36-9b5c-4f74-bdd1-ee210f725461)


*Figure 2: A pair of ED-strings* $T_{1}$ *and* $T_{2}$.

![image](https://github.com/urbanslug/junctions/assets/4144645/7460db95-a1f4-4dc9-a9a3-eb65c195050d)


*Figure 3: A visualization of the intersection graph of the ED-strings in Figure 2 above*


