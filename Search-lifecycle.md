Some diagrams concerning the lifecycle of a search are presented here.

Search terminated by stop criterion
---

The sequence diagram below shows how a search is started and subsequently terminated by a stop criterion while it is running.

When the search is created, it has status `IDLE` and creates its personal stop criterion checker, which holds a reference to the search itself. Any stop criteria added to the search are passed to this checker, after verifying whether the stop criterion is compatible with the search type.

Calling `start()` starts a search run. First the search executes an internal procedure `searchStarted()` which takes care of initialization and checks any requirement, for example whether the search has been configured in a valid way. This check may throw an exception. After initialization, the search instructs the stop criterion checker to start checking in the background (checker runs in a separate thread). Then, the search status changes to `RUNNING` and an internal call is made to the abstract method `runSearch()` which will run the actual search procedure until the search is stopped.

While running, the search may check whether it has been requested to stop using `isRunning()`. This method simply verifies whether the search status is still set to `RUNNING`. At the same time, the stop criterion checker periodically checks whether one of the stop criteria is satisfied by calling `searchShouldStop(Search)` on its contained stop criteria.

[[images/search-lifecycle/search-lifecycle-with-stop-crit.png]]