Some UML diagrams of components in the James extensions module are presented here.

Advanced objectives
---

The extensions contain a `WeightedMultiObjective` which evaluates solutions by computing a weighted sum of a number of other objectives. This allows for simultaneous optimization of multiple objectives, where the weight of each objective corresponds to its importance.

[[images/uml/ext/problems-detailed.png]]

Advanced subset neighbourhoods
---

Two advanced (fixed size) subset neighbourhoods are provided. They generate moves that simultaneously swap multiple IDs, in contrast to the basic moves from the core module which always add and/or delete a single ID only. These larger neighbourhoods might aid in escaping from local optima, but also have a disadvantage: they significantly increase the complexity of finding the best move, when applying searches that generate all moves in every step, and may decrease the probability of obtaining a good neighbour when picking a random move.

The following two neighbourhoods are provided:

 - The **MultiSwapNeighbourhood** generates moves that swap 1 up to k IDs between the selected and unselected set. The maximum number of swaps can be specified when creating the neighbourhood.
 - The **DisjointMultiSwapNeighbourhood** is similar to the previous neighbourhood, with one important difference: it generates moves that always perform a *fixed* number of k swaps, so that neighbourhoods of different sizes are disjoint. This can be an interesting property, for example when applying variable neighbourhood searches, to avoid unnecessary evaluations when proceeding with the next, larger neighbourhood.

Note that the number of possible moves quickly becomes very large for increasing full set size and/or selected subset size. For example, when sampling 30 items out of a set of 100 candidates, the number of possible single swaps is merely 2100 (= 30*(100-30)), while there are already more than [a million possibilities](http://www.wolframalpha.com/input/?i=binom%2830%2C2%29*binom%28100-30%2C2%29) when considering all combinations of 2 swaps. Therefore, these advanced neighbourhoods should be used with care for larger problems, especially in combination with searches that generate all moves in every step.



[[images/uml/ext/neigh-detailed.png]]