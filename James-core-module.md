Detailed information about the architecture of the James core module is provided here, including several UML diagrams:

 - [Overview](#overview)
 - [Problems, searches and neighbourhoods](#problems-searches-and-neighbourhoods)
 - [Detailed search components](#detailed-search-components)
 - [Subset selection](#subset-selection)
 - [Algorithms](#algorithms)

Overview
--------

_[(Back to top)](#)_

The diagram below presents an overview of the key components of the James framework and their interactions.

[[images/uml/core/overview.png]]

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

A wide range of generic algorithms are provided in the James framework, among which many neighbourhood searches. A brief overview is given here.

[[images/uml/core/algo-detailed.png]]

#### Neighbourhood searches

##### Random Descent

*Random Descent* is the most basic neighbourhood search, which iteratively picks a random neighbour and accepts it if and only if it is better than the current solution. Random descent does not termintae internally, so a stop criterion should be provided.

##### Steepest Descent (hill climbing)

*Steepest Descent* is similar to random descent, with the only difference that the best neighbour is always selected instead of a random neighbour, as long as an improvement is obtained. When no more improvement is found, the search stops.

##### Tabu Search

_(**Note**: not yet implemented in the current snapshot)_

*Tabu Search* is based on steepest descent but does not require that an improvement is made in every step, so that the best neighbour of the current solution is always accepted. This may allow the search to escape from local maxima. To avoid revisiting the same solutions over and over again (i.e. traversing cycles in the solution space) the neighbourhood and/or objective function are modified based on a tabu memory.

This memory keeps track of recently visited solutions, presence of specific attributes in these solutions, the frequency of occurrence of these attributes and/or recently/frequently applied moves. Based on this memory -- either *short-term*, *long-term* or a combination of both -- specific solutions are removed from the neighbourhood, or are penalized in terms of their evaluation, to favour unvisited regions which may contain new improvements.

##### Metropolis Search

*Metropolis Search* is an extension of random descent, where a neighbour that does not contain an improvement may still be accepted. The probability to accept such neighbour is proportional to (1) the difference of its evaluation compared to that of the current solution and (2) the *temperature* of the search. Higher temperatures yields higher probabilities to accept inferior moves. Thus, a high temperature allows a lot of freedom to escape from local optima, while lower temperatures ease convergence towards a local or global optimum.

The basic *Metropolis Search* implementation in James has a fixed temperature. It may therefore not be very useful on its own, but it is for example used by the more advanced *Parallel Tempering* algorithm (see below). Also, it can provide insights in the performance of different temperatures.

##### Parallel Tempering

*Parallel Tempering* (also referred to as *Replica Exchange Monte Carlo* or *REMC*) is an advanced neighbourhood search that runs several Metropolis searches with different temperatures, in separate threads. Each of these subsearches repeatedly apply a series of moves on a private solution, where the global best solution found by any replica is tracked by the main search. If a custom initial solution is set for the parallel tempering algorithm, this same initial solution is used by all replicas. Else, every replica starts with a distinct randomly generated initial solution.

Between consecutive runs of the Metropolis subsearches, solutions may be swapped between them, to push the most promising solutions towards the searches with the lowest temperatures, for the sake of convergence. On the other hand, inferior solutions are shifted to hot replicas, where they can be more extensively modified in an attempt to find further improvements. In this way, the hot replicas continuously provide new seeds for the cooler replicas.

##### Variable Neighbourhood Descent (VND)

*Variable Neighbourhood Descent* is an extension of steepest descent which uses a combination of multiple neighbourhoods N<sub>1</sub>, ..., N<sub>k</sub>. Switching neighbourhoods may allow to escape from local optima. First, a steepest descent is performed using neighbourhood N<sub>1</sub>. When this neighbourhood does no longer contain an improvement, the other neighbourhoods N<sub>2</sub>, ..., N<sub>k</sub> are explored one by one. If this leads to an improvement, the steepest descent algorithm continues using neighbourhood N<sub>1</sub>, starting from the improved solution, else, the search terminates.

##### Reduced Variable Neighbourhood Search (RVNS)

*Reduced Variable Neighbourhood Search* is a VND alternative based on random descent. It iteratively selects a random neighbour using the current neighbourhood N<sub>i</sub> (initially starting with N<sub>1</sub>). If this neighbour is no improvement over the current solution, a new neighbour is sampled using the next neighbourhood; else, the neighbour is accepted and the neighbourhood is reset to N<sub>1</sub>. By default, if all neighbourhoods have been explored from the current solution, RVNS cyclically continues with neighbourhood N<sub>1</sub> because it may not yet have been fully explored. If desired, this cycling can be disabled, in which case the search terminates when all neighbourhoods have been explored without success from the current solution.

Except when neighbourhood cycling is disabled, reduced variable neighbourhood search never terminates internally but continues until a stop condition is met.

##### Variable Neighbourhood Search (VNS)

*Variable Neighbourhood Search* is a more advanced multi neighbourhood search compared to VND and RVNS. It applies a combination of neighbourhoods for random *shaking* and an arbitrary other local search to modify solutions after shaking, in an attempt to find a global improvement. The local search algorithm is applied as a black box. More precisely, given a series of shaking neighbourhoods N<sub>1</sub>, ..., N<sub>s</sub> and an arbitrary local search L, each step of VNS consists of:

 1. **Shaking**: sample a random neighbour x' of the current solution x, using shaking neighbourhood N<sub>i</sub> (initially, i = 1).
 2. **Local search**: apply L with x' as initial solution to obtain x'' (best solution found by L).
 3. **Acceptance**: if x'' is an improvement over x, it is accepted as the new current solution and i is reset to 1. Else, x remains the current solution and i is increased by one (cyclically), so that the next shaking neighbourhood will be used in the next step.

By default, VNS applies variable neighbourhood descent (VND) as local search algorithm L, with a distinct list of neighbourhoods. Alternatively, a custom local search may be applied for this purpose.

Variable Neighbourhood Search never terminates internally but continues until a stop criterion is met.

#### Other local searches

##### Piped Local Search

A *Piped Local Search* consists of a composition of a series of other local searches S<sub>1</sub>, ..., S<sub>n</sub>. These local searches are consecutively executed in a pipeline where the best solution found by search S<sub>i</sub>, 1 &le; i < n, is used as initial solution for the next search S<sub>i+1</sub>. The initial solution of search S<sub>1</sub> corresponds to the initial solution that has been set for the piped local search; if none is set, a random initial solution is generated for S<sub>1</sub>. The best solution obtained after applying each local search in the pipeline is eventually returned as the global best solution.

Note that this is a _single step_ search, meaning that execution of the entire pipeline is considered to be one step of the global algorithm, and that the piped search terminates when this step has completed. Moreover, a piped local search can only be started once. After its single step has completed, the search will automatically dispose itself together with all contained local searches, so that it can not be restarted.

#### General searches

##### Random Search

*Random Search* iteratively samples a random solution and checks whether a new best solution has been found. It is a very basic algorithm and can for example be used for comparison with other searches, to assess whether they are able to find better results.

##### Exhaustive Search

*Exhaustive Search* traverses the entire solution space, evaluating and validating every possible solution and selecting the best one. This algorithm *__guarantees__* to find the best solution, but soon becomes infeasible for many problems of realistic size. However, it may be useful for problems with a reasonably small solution space.

Traversing the entire solution space is of course very problem specific, so the exhaustive search algorithm uses a custom solution iterator for this purpose. To apply exhaustive search, such solution iterator must be provided for the considered problem. The exhaustive search algorithm will consider all solutions generated by this solution iterator.

##### LR Subset Search

*LR Subset Search* is a specific heuristics for subset selection. It has two parameters L ≥ 0 and R ≥ 0, with L ≠ R, and its precise execution depends on whether L > R or R > L:
 
 - **L > R:** the search starts with an empty selection and iteratively performs the best L additions followed by the best R removals. The subset size will *increase* while the search progresses.
 - **R > L:** all items are initially selected and the search iteratively performs the best R removals followed by the best L additions. The subset size will *decrease* while the search progresses.
 
When small subsets are desired, it is advised to set L > R because then the desired size is more quickly reached when starting from an empty subset, while setting R > L is most suited for sampling large subsets (larger than half of the entire set). Alternatively, a custom initial solution can be specified before starting the search.

The search terminates as soon as the entire valid subset size range has been explored.

##### Basic Parallel Search

The *Basic Parallel Search* algorithm runs a (possibly heterogeneous) collection of other searches in separate threads and keeps track of the global best solution found by any subsearch. It provides an easy way to create a parallel hybrid search, for example containing different algorithms or multiple instances of the same local search with different initial solutions (multi-start). On multicore machines (with a sufficient amount of cores), algorithms will be executed in parallel.





