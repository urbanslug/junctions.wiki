## ED String Comparison Tasks
More complex comparison tasks beyond checking for the existence of intersection only work with the `graph` subcommand, that is, `junctions graph`.

Constructs an intersection graph between two compacted NFAs allowing us to carry out largely 3 tasks:
  - compute the longest (or shortest) witness given there is a non empty intersection
  - Get the number of unique strings in the language of `T₁` and `T₂`, also assumes a non empty intersection
  - agnostic to there being an non-empty intersection we can compute the matching statistics
    * find the length of the longest prefix of a string starting at some letter in $n_{1}$ or $n_{2}$
    * compute a single value that represents the similarity of 2 ed-strings based on the longest shared strings between $[1,n_{1}]$ and
 $[1,n_{2}]$


### Longest or shortest witness
If an intersection exists get the length of the longest or shortest string we can spell from the start to
end of the intersection graph.

### Size of the multiset
Get the number of unique strings in the language of `T₁` and `T₂` using `-m`.

### Matching statistics
Find the length of the longest prefix of a string starting at some letter which
we specify with `-n` in either the string `1` or `2` which we pass with `-T` and
is a substring in the other elastic degenerate string.

