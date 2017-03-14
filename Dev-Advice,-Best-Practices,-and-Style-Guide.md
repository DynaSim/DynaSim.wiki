# Overview
* Add an empty folder to dynasim directory called '_dev' that is ignored by git, but that triggers developer outputs
* Changes to many files in the codebase might be accelerated by using Codacy and writing our own patterns.
* Always put `rethrow(err)` in a try...catch block. This enables using `dbstop if error` for debugging.
* Put your personal use files that won't be synced to github in '_ignore'
* Reopen old closed issues instead of making new ones

# Tutorials
* Good tutorial on git checkout/revert/reset: https://www.atlassian.com/git/tutorials/undoing-changes.
* Tutorial on pruning branches: http://railsware.com/blog/2014/08/11/git-housekeeping-tutorial-clean-up-outdated-branches-in-local-and-remote-repositories/
* Dealing with submodules: (https://github.com/blog/2104-working-with-submodules) and (https://help.github.com/articles/splitting-a-subfolder-out-into-a-new-repository/)