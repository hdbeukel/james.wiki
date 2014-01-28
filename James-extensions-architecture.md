Some UML diagrams of components in the James extensions module are provided here.

Advanced problem specification
---

The extensions contain a `WeightedMultiObjective` which evaluates solutions by computing a weighted sum of a number of other objectives. This allows for simultaneous optimization of multiple objectives, where the weight of each objective corresponds to its importance.

[[images/uml/ext/problems-detailed.png]]

Advanced subset neighbourhoods
---

Several advanced subset neighbourhoods are provided in the extensions, which generate moves that simultaneously add and/or delete multiple IDs from the set of selected IDs, whereas the basic moves from the core module always add and/or delete a single ID only. These larger neighbourhoods might aid in escaping from local optima, but also have a disadvantage (depending on the specific search): they increase the complexity of finding the best move, if applicable, and may decrease the probability of obtaining a good neighbour when applying a random move, because neighbours become less similar to the current solution.

[[images/uml/ext/algo-neigh-detailed.png]]
