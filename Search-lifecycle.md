Some diagrams concerning the lifecycle of a search are presented here.

Search terminated by stop criterion
---

The sequence diagram below shows how a search is started and subsequently terminated by a stop criterion while it is running.

When the search is created, it has status `IDLE` and creates its personal stop criterion checker, which holds a reference to the search. Any stop criteria added to the search are passed to this checker, after verifying whether the stop criterion is compatible with the specific search type; if not, an exception is thrown.

Calling `start()` starts a search run. First, the search executes an internal procedure `searchStarted()` which takes care of initialization and checks any requirements, for example whether the search has been configured in a valid way. This check may throw an exception. After initialization, the search instructs the stop criterion checker to start checking in the background (runs in a separate thread). Then, the search status changes to `RUNNING` and an internal call is made to the abstract method `runSearch()` which will run the actual search procedure until the search is stopped.

While running, the search may check whether it should to stop using `isRunning()` (for example before every step in a neighbourhood search). This method simply verifies whether the search status is still set to `RUNNING`. At the same time, the stop criterion checker periodically checks whether one of the stop criteria is satisfied by calling `searchShouldStop(Search)` on its contained stop criteria.

When a stop criterion is fulfilled, the stop criterion checker asks the search to stop by calling `stop()`. This sets the search status to `TERMINATING` -- causing `isRunning()` to return false -- but lets the search continue until it can gracefully stop.

As soon as the search has detected that it was requested to stop, `runSearch()` returns and `searchStopped()` is executed. This takes care of any finalization, instruct the stop criterion checker to stop checking, and resets the search state to `IDLE`. Finally, `start()` returns and the search run is complete.

Note that `start()` does not have a return type (void). When the search run is complete, the best solution found during search can be obtained by calling `getBestSolution()`, and `getBestSolutionEvaluation()` for its corresponding evaluation.

An idle search may be restarted. The search state is retained across subsequent runs, including the best solution found so far, and the current solution in case of a neighbourhood search. State elements of specific searches are also retained, e.g. the current neighbourhood in variable neighbourhood search, the tabu memory in tabu search, the already explored part of the search space in exhaustive search, etc.

If desired, the search state may be reset by calling `resetState()`. Then, the next run will behave as if it were the first run. This method should be appropriately extended for every specific search so that the entire search state is indeed reset.

On the other hand, the following metadata applies to the current run only:

 - current runtime
 - current number of steps
 - time/steps since last improvement
 - minimum delta
 - number of accepted/rejected moves

Therefore, stop criteria relying on this metadata operate on a per-run basis.

[[images/search-lifecycle/search-lifecycle-with-stop-crit.png]]

Search coming to its natural end
---

It is possible that a search comes to its natural end instead of being requested to stop by a stop criterion, for example when exhaustive search has explored the entire solution space, when no more improvement is found by a steepest descent search, or if all neighbours have been declared tabu in tabu search.

In such case, the search calls `stop()` internally, which has exactly the same effect as if `stop()` were called by the stop criterion checker. The status first goes to `TERMINATING` and then `IDLE`, after finalization.

The diagram below demonstrates this scenario, where the stop criteria have been omitted.

[[images/search-lifecycle/search-lifecycle-with-natural-end.png]]







