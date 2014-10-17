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

![](https://raw.githubusercontent.com/hdbeukel/james/gh-pages-v0.2/images/uml/core/overview.png)

A `Search` is responsible for solving a given `Problem` with a specific solution type. The search attempts to construct a good solution of this type, where the problem is responsible for evaluating and validating solutions and for generating random solutions (if possible). The problem also indicates whether evaluations are to be maximized or minimized. There is a clear separation between problem specification (left side of the diagram) and search implementation components (right side). In general, the search _only talks_ to the `Problem` interface and the precise problem specification is hidden behind this interface.

A generic `AbstractProblem` is provided which separates data from the objective and constraints (if any). It is parameterized on both the solution and data type. Any custom data type can be used for a specific problem, in combination with an objective and possibly some constraints that evaluate and validate solutions given the data.

A `LocalSearch` is a specific type of search that starts with a given initial solution and somehow modifies this solution in an attempt to improve it. By default, the initial solution is randomly generated. One possible way to modify the current solution is to repeatedly transform it into a similar, neighbouring solution. Such `NeighbourhoodSearch` uses one or more generic neighbourhoods that generate moves to be applied to the current solution, where any neighbourhood that is compatible with the solution type of the problem can be plugged in. Many metaheuristics such as random descent, steepest descent, tabu search, variable neighbourhood search, etc. belong to this class of neighbourhood searches. Of course, the chosen neighbourhood strongly determines the search behaviour.

A search can have one or more stop criteria that request the search to terminate when a certain condition is met (e.g. maximum runtime, maximum number of steps, etc.) if the search did not come to its natural end before that time. Many neighbourhood searches never terminate internally, so that they fully rely on stop criteria for termination. Finally, a search may have several listeners which are informed when certain events occur, e.g. when the search is started and stopped, or whenever a new best solution has been found.

Problems, searches and neighbourhoods
-------------------------------------

_[(Back to top)](#)_

The core module contains two major packages with components related to problem specification and search implementation, respectively.

### Problem specification

The key components of the problems package are shown in the diagram below: the top-level `Problem` interface, the generic `AbstractProblem` implementation and interfaces of objectives and constraints. The data type of an `AbstractProblem` is very problem specific and therefore not confined in any way. A custom class can be used to model the data in combination with objectives and constraints that expect this type of data. The solution type of a `Problem` is required to extend the abstract `Solution` class.

![](https://raw.githubusercontent.com/hdbeukel/james/gh-pages-v0.2/images/uml/core/problems.png)

An `AbstractProblem` separates data from the objective and constraints (if any) to evaluate and validate solutions, respectively. Two types of constraints can be specified:

 - **Rejecting constraints**: solutions that violate any of these constraints will be rejected during search, regardless of their evaluation. The reported best solution found during search will always satisfy all rejecting constraints.

 - **Penalizing constraints**: assign a penalty to a solution's evaluation, reflecting the severeness of the constraint violation. Solutions which are closer to satisfaction will be favoured over solutions which violate the constraints more severely. No penalty is assigned to solutions satisfying the constraints. It is ***not*** guaranteed that the reported best solution found by a search satisfies all penalizing constraints, depending on the interaction of the evaluation (objective) and penalties (constraints). The precise penalties should be carefully chosen.
 
It is allowed to combine any number of rejecting and penalizing constraints in a problem definition.

The `Solution` class specifies three abstract methods used to detect equality of solutions, to compute
corresponding hash codes and to copy solutions. The default implementations of `equals(Object)` and `hashCode()`
from the Java `Object` class have been erased so that all solution types are required to provide an appropriate
value-based implementation.

Calling `copy()` should return an identical solution which does not share any references with
the original solution (deep copy). It is required that the copy has the exact same type as the
original solution.
A convenient static method `checkedCopy(T)` is provided in `Solution` to create type safe copies.
This method can be used to copy an object of any solution type `T` and
returns a copy of the exact same type `T` given that the general contract of `copy()`
is followed in all subclasses of `Solution`.
If a type mismatch occurs, a detailed exception is thrown that precisely indicates the cause of this mismatch
(probably an implementation mistake).

### Search application

The main search related components are displayed in the diagram below. It shows all public methods of the abstract `Search` class and the more specific `LocalSearch` and `NeighbourhoodSearch` subclasses. These include general methods to start and stop the search, to attach search listeners or stop criteria, to get the best solution found so far and to access metadata such as the current runtime. A local search also has methods to set and access the current solution and its evaluation. If the current solution is not set before starting the search, a random initial solution will be generated by most local searches. A neighbourhood search adds methods to access metadata about the number of accepted and rejected moves, which have been generated by the neighbourhood(s) in an attempt to improve the current solution.

![](https://raw.githubusercontent.com/hdbeukel/james/gh-pages-v0.2/images/uml/core/search.png)

The class of neighbourhood searches is further subdivided into two types: `SingleNeighbourhoodSearch` and `MultiNeighbourhoodSearch`. The former provides an abstraction of neighbourhood searches with a single neighbourhood, e.g. random descent, steepest descent or Metropolis search, while the latter represents a neighbourhood search with multiple neighbourhoods, such as variable neighbourhood descent or variable neighbourhood search.

One or more search listeners may be attached to a search, which are informed when certain events occur, as defined in the `SearchListener` interface. Callbacks are for example fired when the search has started or stopped, and when a new best solution has been found. These are extended in the `LocalSearchListener` interface with a local search specific callback fired whenever the current solution has been modified.

Furthermore, any number of stop criteria can be specified for a search. Each `StopCriterion` is repeatedly verified during search and the search is requested to terminate as soon as some stop criterion is satisfied. For searches that do not terminate internally, such as random descent, at least one stop criterion should be specified to ensure termination. For other searches such as steepest descent, external stop criteria are optional.

A search has a specific status at every point in time, represented by the `SearchType` enumeration. It can either be `IDLE`, `INITIALIZING`, `RUNNING`, `TERMINATING` or `DISPOSED`. A search is `IDLE` when it has just been created or after it has completed a search run. When a search is started, it first goes to status `INITIALIZING` and then `RUNNING`. When an active search is requested to stop, its status changes to `TERMINATING` and the search will stop when the current step is complete, after which its status will go back to `IDLE`. An idle search may be (re)started, or it may be disposed upon which all of its resources are released and the search goes to status `DISPOSED`. After being disposed, a search can not be restarted. More details about the lifecycle of a search are available [here](Search-lifecycle).

##### Neighbourhood definitions

A neighbourhood search uses one or more neighbourhoods to generate moves that are applied to the current solution in an attempt to improve it. Such neighbourhoods are defined by the `Neighbourhood` interface. They are capable of generating a random move or a set of all possible moves that modify a given solution into a similar, neighbouring solution. A `Move` can be applied to a solution to transform it into the corresponding neighbour and can also be undone to go back to the current solution.

![](https://raw.githubusercontent.com/hdbeukel/james/gh-pages-v0.2/images/uml/core/neigh.png)

Detailed search components
--------------------------

_[(Back to top)](#)_

The UML diagram below shows some more details of the search components. In addition to the public methods introduced before, some protected methods of `Search`, `LocalSearch` and `NeighbourhoodSearch` are also shown here. These can be called from within the implementation of a specific search, for example to evaluate or validate considered moves and to update the current or best solution.

![](https://raw.githubusercontent.com/hdbeukel/james/gh-pages-v0.2/images/uml/core/search-detailed.png)

The protected methods `searchStarted()`, `searchStopped()` and `searchDisposed()` may be overriden to perform custom initialization and finalization before and after each search run, and to release all resources when a search has been diposed, respectively.

The `searchStep()` method is the only abstract method of any search. This method is repeatedly called during a search run, until the search is requested to stop or comes to its natural end. Every specific algorithm implements it according to its search strategy. Some searches might consist of a single step only, and terminate when this step is complete. Other searches might repeatedly perform actions in a series of steps, such as neighbourhood searches which repeatedly modify the current solution.

The diagram also lists several specific stop criteria that can be attached to a search:

 - maximum runtime
 - maximum number of steps
 - maximum time without improvement
 - maximum steps without improvement
 - minimum delta (amount of improvement between consecutive best known solutions)

Note that the metadata that corresponds to these stop criteria applies to the current search run only (see [search lifecycle](Search-lifecycle)). Every search has an internal `StopCriterionChecker` which periodically checks the stop criteria while the search is running and requests the search to stop as soon as one of the stop criteria is satisfied.

Subset selection
----------------

_[(Back to top)](#)_

The core module of James contains specific components for subset selection. These are introduced here. Similar components for other types of problems can easily be added.

### Subset selection problems

To use the provided components it is required that every item in the data set is identified using a unique integer ID. Any subset selection problem is then translated into selection of a subset of these IDs. The data set provides the link between IDs and properties of the corresponding items, which are for example used by the objective and constraints to evaluate and validate a selected subset.

![](https://raw.githubusercontent.com/hdbeukel/james/gh-pages-v0.2/images/uml/core/problems-detailed.png)

A predefined `SubsetProblem` is provided, which is an extension of the general `AbstractProblem`. Specific subset selection problems can be defined by plugging in data, an objective and possibly some constraints in a `SubsetProblem` instance, and specifying the minimum and maximum subset size.

The solution type of a subset problem is fixed to the predefined type `SubsetSolution`. Such subset solution models the set of currently selected and unselected IDs. A subset problem is able to generate random or empty subset solutions and can evaluate and validate any given subset solution, relying on the objective, constraints and underlying data.

A subset problem has data type `IntegerIdentifiedData`. A data class, e.g. `MyData`, should be provided by implementing this interface which contains a single method `getIDs()` that returns the set of all IDs. The problem needs to know these IDs, e.g. to generate a random selection. In addition to this required method `getIDs()` the data can contain other custom methods used to access properties of selected items based on their IDs.

The objective and constraints of a subset selection problem should have solution type `SubsetSolution` and data type `MyData`. Given any subset solution, the currently selected IDs can be retrieved and the data can be accessed to evaluate or validate the solution. As the data type is set to `MyData` all custom methods are also available when implementing the objective and constraints.

### Subset neighbourhoods

The core module contains several subset neighbourhoods that generate moves to modify the set of selected IDs by adding, deleting or swapping some IDs. These neighbourhoods can be used for any subset selection problem.

![](https://raw.githubusercontent.com/hdbeukel/james/gh-pages-v0.2/images/uml/core/neigh-detailed.png)

The basic neighbourhoods always add and/or remove a single ID only:

 - The **SingleSwapNeighbourhood** generates moves that remove an ID from the set of selected IDs and replace it with an other ID which is currently not selected. This operation is referred to as a swap. With this neighbourhood subset solutions will always remain of the same size.

 - The **SinglePerturbationNeighbourhood** adds and/or deletes an ID to/from the selection. This neighbourhood contains the single swap neighbourhood but is also suited for variable size subset selection. A minimum and maximum subset size should be specified and the neighbourhood will never generate moves that violate these bounds. If the subset size is fixed, i.e. if the minimum and maximum size are equal, it is advised to use the single swap neighbourhood instead, which has been optimized for this case.

Two advanced, larger neighbourhoods are also provided for fixed size subset selection, which perform multiple swaps in a single move. These larger neighbourhoods might aid in escaping from local optima, but also have a disadvantage: they significantly increase the time to find the best move, if applicable, and may decrease the probability of obtaining a good neighbour when sampling a random move.

![](https://raw.githubusercontent.com/hdbeukel/james/gh-pages-v0.2/images/uml/core/neigh-adv-detailed.png)

 - The **MultiSwapNeighbourhood** generates moves that simultaneously swap 1 up to k IDs.
   The maximum number of swaps k is specified when creating the neighbourhood.

 - The **DisjointMultiSwapNeighbourhood** is similar to the multi swap neighbourhood, with one important
   difference: it generates moves that always perform a _fixed_ number of k swaps, so that neighbourhoods
   of different sizes are _disjoint_.

Note that the number of possible moves quickly becomes very large for increasing data set size and/or selected subset size. For example, when sampling 30 items out of 100 candidates the number of possible single swaps is 2100 (= 30*(100-30)) while there are already more than [a million possibilities](http://www.wolframalpha.com/input/?i=binom%2830%2C2%29*binom%28100-30%2C2%29) when considering all combinations of 2 swaps. Therefore, these advanced neighbourhoods should be used with care for larger problems, especially in combination with searches that generate all moves in every step (e.g. steepest descent).

Of course, it is not always possible (or desired) to use one of the available subset neighbourhoods for a specific subset selection problem. In such case, a custom neighbourhood can be provided by implementing the `Neighbourhood` interface with solution type `SubsetSolution`. Given a subset solution, this custom neighbourhood may generate any `AdditionMove`, `DeletionMove`, `SwapMove` or `GeneralSubsetMove` to modify the solution.

Algorithms
----------

_[(Back to top)](#)_

A wide range of generic optimization algorithms are provided in the James framework, among which many neighbourhood searches. For a description of all available algorithms, we refer to the [James website](http://www.jamesframework.org/docs/#algorithms).

![](https://raw.githubusercontent.com/hdbeukel/james/gh-pages-v0.2/images/uml/core/algo-detailed.png)



