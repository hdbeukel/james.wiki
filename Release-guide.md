JAMES release checklists
===

Release submodule version x.y.z (extensions/examples)
---

- remove SNAPSHOT suffix from version
- only stable dependencies
- update CHANGES file (set release date!)
- deploy submodule with release profile
- create GitHub release x.y.z in submodule
- extensions only: put new version API on website (gh-pages)
- move to next snapshot version
- pull submodule changes in main project (auto snapshot deploy + API update from Travis)
- gh-pages: update Jekyll config file with new snapshot version number
- gh-pages-next-release: update Jekyll config file with new stable version number
- gh-pages-next-release: update RSS to broadcast new release
- once synced to Maven Central Repository (from sonatype):
   - deploy website for new release
   - deploy wiki for new release

Release module-wide version x.y
---

- remove SNAPSHOT suffix from version(s) in submodules and main project (parent POM)
- only stable dependencies
- update CHANGES file(s) in submodules (set release dates!)
- pull submodule changes in main project
- deploy main project with release profile
- create GitHub release x.y in submodules and main project
- core + extensions: put new version API on website (gh-pages)
- move to next snapshot version in submodules and main project
- pull submodule changes in main project (auto snapshot deploy + API update from Travis)
- gh-pages: update Jekyll config file with new snapshot version numbers
- gh-pages-next-release: update Jekyll config file with new stable version numbers
- gh-pages-next-release: update RSS to broadcast new release
- once synced to Maven Central Repository (from sonatype):
   - deploy website for new release
   - deploy wiki for new release