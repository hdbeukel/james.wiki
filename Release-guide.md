JAMES release checklist
===

Release submodule version x.y.z (extensions/examples)
---

- remove SNAPSHOT suffix from submodule version (POM)
- only stable dependencies (POM)
- update CHANGES file (set release date!)
- push submodule to GitHub [skip ci]
- deploy submodule with release profile
- create GitHub release x.y.z in submodule
- pull git tag of release locally
- extensions only: put new version API on website (gh-pages)
- move to next snapshot (POM + new header in CHANGES) - update parent reference and dependencies on other modules if applicable
- push submodule to GitHub (Travis: auto snapshot deploy + API update)
- upgrade to latest submodule snapshot in main project
- gh-pages: update Jekyll config file with new submodule snapshot version number
- once synced to Maven Central Repository (from sonatype):
   - update Jekyll config file with new submodule stable version number
   - update RSS to broadcast new release
   - update wiki and/or website if necessary
   - announce new version on user forum

Release module-wide version x.y
---

- remove SNAPSHOT suffix from versions in submodules (POM) - update parent references if applicable
- only stable dependencies (POM)
- update CHANGES files in submodules (set release dates!)
- push submodules to GitHub [skip ci]
- upgrade to latest submodule versions in main project
- remove SNAPSHOT suffix from parent version (POM)
- push main project to GitHub [skip ci]
- deploy main project with release profile
- create GitHub release x.y in submodules and main project
- pull git tags of release locally in submodules and main project
- core + extensions: put new version API on website (gh-pages)
- move to next snapshot in submodules (POM + new header in CHANGES) - update parent references if applicable
- push submodules to GitHub [skip ci]
- upgrade to latest submodule snapshots in main project
- set main project version number to next snapshot (POM)
- push main project to GitHub (Travis: auto snapshot deploy + API update)
- gh-pages: update Jekyll config file with new snapshot version numbers
- gh-pages-next-release: update Jekyll config file with new stable version numbers
- gh-pages-next-release: update RSS to broadcast new release
- once synced to Maven Central Repository (from sonatype):
   - deploy website for new release
   - deploy wiki for new release
   - announce new version(s) on user forum
