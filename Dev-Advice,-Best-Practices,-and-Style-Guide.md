# Overview
* Add an empty folder to dynasim directory called '_dev' that is ignored by git, but that triggers developer outputs
* Changes to many files in the codebase might be accelerated by using Codacy and writing our own patterns.
* Always put `rethrow(err)` in a try...catch block. This enables using `dbstop if error` for debugging.
* Put your personal use files that won't be synced to github in '_ignore'
* Reopen old closed issues instead of making new ones
* If commit references an issue, make the first line of the message "iss #XXX Max 50 char summary" followed by more explanation as needed on subsequent lines.
* Always use `fileparts2` instead of `file parts`

## Branches
- Master is the working branch for debugging monthly feature updates
- Hot fixes as commits in stable, then merge into master and dev.
- Bug fixes as commits in master.
- Larger changes like new features merged into dev branch from separate issue branches.
- Monthly (last Friday of each month) unit test of master, merge master into stable, followed by merging dev into master

# Tutorials
* Good tutorial on undoing changes (using git checkout/revert/reset): https://www.atlassian.com/git/tutorials/undoing-changes.
* Tutorial on pruning branches: http://railsware.com/blog/2014/08/11/git-housekeeping-tutorial-clean-up-outdated-branches-in-local-and-remote-repositories/
* Dealing with submodules: see section in (https://github.com/DynaSim/DynaSim/wiki/Developer-Q&A)
* [Matlab Unit Testing](https://www.mathworks.com/help/matlab/function-based-unit-tests.html)