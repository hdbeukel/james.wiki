This page contains detailed information about the lifecycle of a search.

State diagram
---

Each search has a specific status at every point in time, which can be `IDLE`, `INITIALIZING`, `RUNNING`, `TERMINATING` or `DISPOSED`. When a search is created it has status `IDLE`. An idle search may be started by calling `start()` which will change the status to `INITIALIZING`. After initialization, the status goes to `RUNNING` until the search is requested to stop. Calling `stop()` sets the status to `TERMINATING` but the search is allowed to finish its current step so that it can gracefully terminate. Subsequently, the search run is complete and the status goes back to `IDLE`.

An idle search may be restarted several times, and its settings may be changed in between subsequent runs. However, when a search is no longer used, it should be disposed by calling `dispose()`. A disposed search will release all its resources and can never be restarted. It is important to always call `dispose()` after the last search run to ensure proper termination of the application, i.e. to prevent that searches are still holding on to vital resources that might prevent termination (such as active thread pools).

[[images/state-diagram/state-diagram.png]]

Search terminated by stop criterion
---

The sequence diagram below shows how a search is started and subsequently terminated by a stop criterion while it is running.

[[images/search-lifecycle/search-lifecycle-with-stop-crit.png]]

When the search is created, it has status `IDLE` and creates its personal stop criterion checker, which holds a reference to the search. Any stop criteria added to the search are passed to this checker, after verifying compatibility.

Calling `start()` starts a search run. First, the status goes to `INITIALIZING` and the search executes an internal procedure `searchStarted()` which takes care of initialization and may check some requirements, for example whether the search has been configured validly. This check may throw an exception. Subsequently, the search instructs the stop criterion checker to start checking in the background. For this purpose, the checker schedules a task for periodical execution, by default with a period of 1 second, in a separate thread. Then, the search status changes to `RUNNING` and a loop is initiated in which `searchStep()` is iteratively called until `continueSearch()` returns `false` because the search was requested to stop.

At the same time, the stop criterion checker periodically checks whether one of the stop criteria is satisfied by calling `searchShouldStop(Search)` on each of the contained stop criteria. When some stop criterion is fulfilled, the checker asks the search to stop by calling `stop()`. This sets the search status to `TERMINATING` -- causing `continueSearch()` to return `false` -- but lets the search continue until it has finished its current step. Upon requesting the search to stop, the checker also cancels further executions of the scheduled task dedicated to checking the stop criteria.

Before the next iteration of the search loop, the search detects that is was requested to stop, so the loop is terminated. Subsequently, `searchStopped()` is executed internally, which takes care of any finalization. Finally, the search status goes back to IDLE and `start()` returns, as the search run is now complete.

Note that `start()` does not have a return type (void). When the search run is complete, the best solution found during search can be obtained using `getBestSolution()`, and `getBestSolutionEvaluation()` for its corresponding evaluation.

An idle search may be restarted. The search state is retained across subsequent runs, including the best solution found so far, and the current solution in case of a neighbourhood search. State elements of specific searches, such as the current neighbourhood in variable neighbourhood search, the tabu memory in tabu search, the already explored part of the search space in exhaustive search, etc. are also retained across runs -- unless explicitly stated otherwise in their documentation.

On the other hand, the following metadata applies to the current run only:

 - current runtime
 - current number of steps
 - time and steps without improvement
 - minimum delta
 - number of accepted and rejected moves (for neighbourhood searches only)

Therefore, stop criteria relying on this metadata operate on a per-run basis.

When a search is no longer used, it may be disposed by calling `dispose()`, upon which the search releases all
its resources. A disposed search can not be (re)started. It is strongly advised to always dispose a search that is no longer used, as not doing so may prevent termination of the application after the last search run (because the search might be holding on to some resources).

Search coming to its natural end
---

It is possible that a search comes to its natural end instead of being requested to stop by its stop criterion checker, for example when exhaustive search has explored the entire solution space, when no more improvement is found by a steepest descent search, or if all neighbours have been declared tabu in tabu search.

In such case, the search calls `stop()` from within `searchStep()`, which has exactly the same effect as if `stop()` were called by the stop criterion checker. The status first goes to `TERMINATING` and then `IDLE`, after finalization.

The diagram below demonstrates this scenario. The stop criterion checker is again included in the diagram, but now it is never activated since no stop criteria have been assigned. Calling `startChecking()` simply does not have any effect, i.e. the task dedicated to checking the stop criteria is never scheduled.

When the search has stopped, it informs the checker that it can stop checking. In this particular scenario, this call could have been omitted since the checker was inactive, but in general, it may very well be actively checking stop criteria when the search terminates internally. In such case, it is important that the search does terminate the checker.

[[images/search-lifecycle/search-lifecycle-natural-end.png]]




