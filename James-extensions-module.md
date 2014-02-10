Some UML diagrams of components in the James extensions module are presented here.

Advanced objectives
---

The extensions contain a `WeightedMultiObjective` which evaluates solutions by computing a weighted sum of a number of other objectives. This allows for simultaneous optimization of multiple objectives, where the weight of each objective corresponds to its importance.

[[images/uml/ext/problems-detailed.png]]

Advanced subset neighbourhoods
---

__Note: these advanced neighbourhoods have not yet been implemented in the current snapshot.__

Several advanced subset neighbourhoods are provided in the extensions, which generate moves that simultaneously add and/or delete multiple IDs to/from the set of selected IDs, whereas the basic moves from the core module always add and/or delete a single ID only. These larger neighbourhoods might aid in escaping from local optima, but also have a disadvantage (depending on the specific search): they increase the complexity of finding the best move, if applicable, and may decrease the probability of obtaining a good neighbour when applying a random move, because neighbours become less similar to the current solution.

The following neighbourhoods are provided:

 - The **MultiSwapNeighbourhood** generates moves in which a number of selected and unselected IDs are swapped (fixed subset size). The maximum number of swaps can be specified.
 - The **DisjointMultiSwapNeighbourhood** is similar to the previous neighbourhood, with one important difference: it generates moves that perform a *fixed* instead of a *maximum* number of swaps, so that neighbourhoods of different sizes are disjoint. This may be a very interesting property, for example in the context of variable neighbourhood searches.
 - The **MultiPerturbationNeighbourhood** generates moves that add and/or delete a (possibly different) number of IDs to/from the set of selected IDs. Therefore, it is suited for selection of subsets with variable size. The maximum number of additions and deletions can be specified.
 - The **DisjointMultiPerturbationNeighbourhood** is again similar to the previous neighbourhood, with the single difference that neighbourhoods of different sizes are now disjoint.

[[images/uml/ext/neigh-detailed.png]]