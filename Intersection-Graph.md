
Constructs an intersection graph between two compacted NFAs allowing us to carry out largely 3 tasks
  - compute the longest (or shortest string) given there is a non empty intersection
  - Get the number of unique strings in the language of `T₁` and `T₂`, also assumes a non empty intersection
  - agnostic to there being an non-empty intersection we can compute the matching statistics
    * find the length of the longest prefix of a string starting at some letter in $n_{1}$ or $n_{2}$
    * compute a single value that represents the similarity of 2 ed-strings based on the longest shared strings between $[1,n_{1}]$ and
 $[1,n_{2}]$

