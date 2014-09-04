Detailed information about the architecture of the James framework is provided here, including several UML diagrams:

 - [Overview](#overview)
 - [Problems, searches and neighbourhoods](#problems-searches-and-neighbourhoods)
 - [Detailed search components](#detailed-search-components)
 - [Subset selection](#subset-selection)
 - [Algorithms](#algorithms)

Overview
--------

_[(Back to top)](#)_

The diagram below presents an overview of the key components of the James framework and their interactions.

![](http://www.jamesframework.org/images/wiki/uml/core/overview.svg)

A `Search` is responsible for solving a given `Problem`, with a specific solution type. This solution type is specified using Java generics, as a parameter `SolutionType`. The search will (attempt to) construct a solution of this type to solve the problem, while the problem itself is responsible for evaluating and validating solutions, and generating random solutions. The problem also indicates whether evaluations are to be maximized or minimized. There is a clear separation between concepts used for problem specification (left side of the diagram) and search implementation (right side). In general, the search _only talks_ to the `Problem` interface and the precise problem specification is hidden behind this interface.

A useful abstraction is provided by `ProblemWithData`, which divides the problem into the underlying data, an objective and possibly some constraints. This class is parameterized on both the solution type and data type. Any custom data type can be defined and used for a specific problem, in combination with an objective that evaluates solutions, given this data, and possibly some constraints that validate solutions, again using the same data.

The `LocalSearch` class models abstract local search algorithms, a subset of all searches, that start with a given initial solution and modify this solution in an attempt to improve it. The initial solution is often randomly generated. One possible way to modify the current solution is to repeatedly transform it into a similar, neighbouring solution. This family of algorithms is represented by the `NeighbourhoodSearch` class, which is a subset of all local searches. A neighbourhood search uses one or more neighbourhoods to generate moves that are applied to the current solution. Many metaheuristics such as random descent, steepest descent, tabu search, variable neighbourhood search, etc. belong to this family of neighbourhood searches.

A search can have one or more stop criteria that request the search to terminate when a certain condition is met (e.g. maximum runtime, maximum number of steps, etc.) if the search did not come to its natural end before that time. Many neighbourhood searches never terminate internally, so that they fully rely on stop criteria for termination. Finally, a search may have several listeners which are informed when certain events occur, e.g. when the search is started and stopped, or whenever a new best solution has been found.

Problems, searches and neighbourhoods
-------------------------------------

_[(Back to top)](#)_

The core module of James consists of two major packages containing components related to problem specification and search implementation, respectively, which are both further subdivided in smaller packages.

The key components of the problems package are shown in the diagram below: the general `Problem` interface, the abstract class `ProblemWithData`, and interfaces of objectives and constraints. The `DataType` is not confined in any way, as this is of course very problem specific; therefore any object can be used to model the data, in combination with objectives and constraints that handle this type of data.

When using `ProblemWithData`, the data is separated from the objective and the constraints (if any). The objective is used to evaluate solutions, using the data, and two types of constraints can be specified:

 - **Rejecting constraints**: solutions that violate any of these constraints will be rejected during search, regardless of their evaluation. For such solutions, `rejectSolution(...)` of the `Problem` interface will return `true`.

 - **Penalizing constraints** do not immediately reject solutions, but assign a penalty to their evaluation computed by the objective function, where the precise penalty is usually designed to reflect the severeness of the violation. Solutions which are closer to satisfaction will then be favoured over solutions which violate the constraints more severely. No penalty is assigned to solutions satisfying the constraints.

Every problem has a corresponding solution type, which is required to extend the abstract class `Solution`. This class specifies three abstract methods used to detect equality of solutions, to compute
corresponding hash codes and to copy solutions. The methods `equals(Object)` and `hashCode()` have
been overridden to call `isSameSolution(Solution)` and `computeHashCode()`, respectively. In this way,
it is imposed that all solution types implement a value-based equality check with corresponding hash
codes. Calling `copy()` should return an identical solution, which does not share any references with
the original solution (deep copy). It is required that the returned copy has the exact same type as the
solution on which `copy()` was called.

A static method `checkedCopy(T)` is provided in `Solution` to create type safe copies. This
method can be used to copy any solution type `T` that extends `Solution` and returns a copy of the
exact same type `T`, given that the general contract for the `copy()` method is followed in all subclasses of `Solution`. If a type mismatch occurs, an exception will be thrown that precisely
indicates the cause of this mismatch.

[[images/uml/core/problems.png]]

The main search related components are displayed in the diagram below. It shows all public methods of the abstract `Search` class and the `LocalSearch` and `NeighbourhoodSearch` subclasses. These include general methods to start and stop the search, to attach search listeners or stop criteria, to get the best solution found so far and to access metadata such as the current runtime. A local search also has methods to set and access the current solution and its evaluation. If the current solution is not set before starting the search, a random initial solution will be generated by most local searches. A neighbourhood search adds methods to access metadata about the number of accepted and rejected moves, which have been generated by the neighbourhood(s) in an attempt to improve the current solution.

The family of neighbourhood searches is further subdivided into two classes: `SingleNeighbourhoodSearch` and `MultiNeighbourhoodSearch`. The former provides an abstraction of neighbourhood searches with a single neighbourhood, e.g. random descent, steepest descent or Metropolis search, while the latter represents a neighbourhood search with multiple neighbourhoods, such as variable neighbourhood descent or variable neighbourhood search.

One or more search listeners may be attached to a search, which are informed when certain events occur, as defined in the `SearchListener` interface. Callbacks are for example fired when the search has started or stopped, or when a new best solution has been found. These are extended in the `LocalSearchListener` interface with a local search specific callback fired whenever the current solution has been modified.

Furthermore, one or more stop criteria can be specified for a search, as defined in the `StopCriterion` interface. These stop criteria are repeatedly verified during search and the search is requested to terminate as soon as some stop criterion is satisfied. For searches that do not terminate internally, such as random descent, at least one stop criterion should be specified to ensure termination. For other searches such as steepest descent, which terminates when the neighbourhood no longer contains an improvement, stop criteria are optional.

Each search has a specific status at every point in time, represented by the `SearchType` enumeration. It can either be `IDLE`, `INITIALIZING`, `RUNNING`, `TERMINATING` or `DISPOSED`. A search is `IDLE` when it has just been created or after it has completed a search run. When a search is started, it first goes to status `INITIALIZING` and then `RUNNING`. When an active search is requested to stop, its status changes to `TERMINATING` and the search will stop when the current step is complete, after which its status will go back to `IDLE`. An idle search may be (re)started, or it may be disposed upon which all of its resources are released and the search goes to status `DISPOSED`. After being disposed, a search can not be restarted. More details about the lifecycle of a search are available [here](Search-lifecycle).

[[images/uml/core/search.png]]

A neighbourhood search uses one or more neighbourhoods to generate moves that are applied to the current solution, in an attempt to improve it. Such neighbourhoods are defined by the `Neighbourhood` interface. They are capable of generating a random move or a set of all possible moves that modify a given solution into a similar, neighbouring solution. As defined in the `Move` interface, a move can be applied to the solution to transform it into the corresponding neighbour, and can be undone to go back to the current solution.

[[images/uml/core/neigh.png]]

Detailed search components
--------------------------

_[(Back to top)](#)_

The UML diagram below shows some more details of the abstract search classes. In addition to the public methods introduced before, some protected utility methods of `Search`, `LocalSearch` and `NeighbourhoodSearch` are also shown here. These can be called from within the search implementation, for example to check whether a solution improves over an other solution, to update the best solution, to evaluate and subsequently either accept or reject a move, etc.

The protected methods `searchStarted()`, `searchStopped()` and `searchDisposed()` may be overriden to provide custom initialization and finalization before and after a search run, and to release all resources when a search has been diposed, respectively.

The `searchStep()` method is the only abstract method of any search. This method is repeatedly called during a search run, until the search is requested to stop or comes to its natural end. Every specific algorithm implements it according to its search strategy. Some searches might consist of a single step only, and terminate when this step is complete. Other searches might repeatedly perform actions in a series of steps, such as neighbourhood searches which repeatedly modify the current solution.

The diagram below also lists several stop criteria that can be attached to any search:

 - maximum runtime
 - maximum number of steps
 - maximum time without improvement
 - maximum steps without improvement
 - minimum delta (amount of improvement between consecutive best known solutions)

Note that the metadata used for these stop criteria applies to the current run only, in case the search has been (re)started several times (see [search lifecycle](Search-lifecycle)). Every search has an internal `StopCriterionChecker` which is responsible for periodically checking the stop criteria while the search is running, requesting the search to stop as soon as one of the stop criteria is satisfied.

[[images/uml/core/search-detailed.png]]

Subset selection
----------------

_[(Back to top)](#)_

As James is mainly focused on subset selection problems, the core module contains specific components for subset selection. These are introduced here.

### Subset selection problems

Subset problems are modelled at an abstract level by assuming that all items in the entire set, from which a subset is to be selected, are uniquely identified by an integer ID. The problem then comes down to selecting a subset of IDs, where the data provides the connection between these IDs and the properties of the underlying items. This subset data is then used by the objective and constraints to evaluate a given subset solution.

For this purpose, an abstract class `SubsetProblemWithData` is provided, which is an extension of the general `ProblemWithData` class. A specific subset selection problem can then be defined by plugging in the subset data, an objective and possibly some constraints. Also, the minimum and maximum subset size, or a fixed subset size, should be specified.

The solution type of a subset problem is fixed to `SubsetSolution`. Such subset solution models the set of currently selected IDs, currently unselected IDs, and all IDs, where the latter is the union of the former two. A subset problem is able to generate random or empty subset solutions, and can evaluate and validate any given subset solution, relying on the objective, constraints and underlying data.

A data class, e.g. `MySubsetData` should be provided, which is required to implement the `SubsetData` interface. This interface contains a single method `getIDs()` that should return the set of IDs of all items from which a subset is to be selected. The problem needs to know these IDs, for example to be able to generate a random solution. In addition to this required method `getIDs()`, the data can contain any other custom methods used to access properties of selected items from within the implementations of the objective and constraints.

The objective and constraints of a subset selection problem should have solution type `SubsetSolution` and data type `MySubsetData`, repsectively. Given any subset solution, the currently selected IDs can be retrieved from this solution and the data can be accessed to evaluate or validate the solution. As the data type is set to `MySubsetData`, all custom data access methods are available.

The UML diagram below visualizes these subset problem components and their relation to the general problem components.

[[images/uml/core/problems-detailed.png]]

### Subset neighbourhoods

To be able to apply a neighbourhood search, it is required to define one or more neighbourhoods that generate moves for a specific solution type. The framework contains several general subset neighbourhoods which create moves that modify the set of selected IDs by adding, deleting or swapping some IDs. These neighbourhoods can be reused for any subset selection problem. The basic neighbourhoods always add and/or remove a single ID only:

 - The **SingleSwapNeighbourhood** generates moves that remove an ID from the set of selected IDs and replace it with an other ID which is currently not selected. This operation is referred to as a swap. Using this neighbourhood, subset solutions will always remain of the same size.

 - The **SinglePerturbationNeighbourhood** is a larger neighbourhood that adds and/or deletes an ID to/from the selection. This neighbourhood contains the single swap neighbourhood but is also suited for variable size subset selection, as it also generates moves that only add or only deleted an ID. A minimum and maximum desired subset size should be specified, and the neighbourhood will never generate moves that violate these bounds. If the subset size is fixed, i.e. if the minimum and maximum size are equal, it is advised to use the single swap neighbourhood instead, which has been optimized for this scenario.

[[images/uml/core/neigh-detailed.png]]

Two advanced, larger neighbourhoods are also provided for fixed size subset selection, which perform multiple swaps in a single move. These larger neighbourhoods might aid in escaping from local optima, but also have a disadvantage: they significantly increase the complexity of finding the best move, if applicable, and may decrease the probability of obtaining a good neighbour when sampling a random move.

 - The **MultiSwapNeighbourhood** generates moves that simultaneously swap 1 up to k IDs.
   The maximum number of swaps k is specified when creating the neighbourhood.

 - The **DisjointMultiSwapNeighbourhood** is similar to the multi swap neighbourhood, with one important
   difference: it generates moves that always perform a _fixed_ number of k swaps, so that neighbourhoods
   of different sizes are _disjoint_. This can be an interesting property, for example when applying variable
   neighbourhood searches.

Note that the number of possible moves quickly becomes very large for increasing full set size and/or selected subset size. For example, when sampling 30 items out of a set of 100 candidates, the number of possible single swaps is merely 2100 (= 30*(100-30)), while there are already more than [a million possibilities](http://www.wolframalpha.com/input/?i=binom%2830%2C2%29*binom%28100-30%2C2%29) when considering all combinations of 2 swaps. Therefore, these advanced neighbourhoods should be used with care for larger problems, especially in combination with searches that generate all moves in every step.

[[images/uml/core/neigh-adv-detailed.png]]

Of course, it is not always possible (or desired) to use one of the available general subset neighbourhoods for a specific subset selection problem. In such case, a custom neighbourhood can be provided by implementing the `Neighbourhood` interface with solution type `SubsetSolution`. If any additional data is required to decide which subset moves to produce, this can easily be provided to the neighbourhood, for example through its constructor. Given a subset solution, this custom neighbourhood may then generate any `AdditionMove`, `DeletionMove`, `SwapMove` or `GeneralSubsetMove` used to modify this solution.

Algorithms
----------

_[(Back to top)](#)_

A wide range of generic optimization algorithms are provided in the James framework, among which many neighbourhood searches. For a description of all available algorithms, we refer to the [James website](http://www.jamesframework.org/docs/#algorithms).

[[images/uml/core/algo-detailed.png]]



