Monthly (last Friday of each month), the branches should be merged in a particular manner:
1) Unit test debug and proceed if no errors
1) Merge debug into master with `git merge debug --no-commit`, so that one can still edit the commit
1) Hard copy any submodules, e.g. MDD, into master as part of same commit
1) Remove any dev files, like `/demos/devDemos`
1) Do `git commit`
1) Merge debug into dev to ensure all debugging changes appear in dev
1) Merge dev into debug to ensure all new features can be debugged in the upcoming month

At this point, master is now the same as the old debug branch, but with hard-copied submodules. Debug and dev should be identical. For the next month, debug branch will be tested and debugged, while dev is for new features. The average developer should be using debug, and adding features to dev.