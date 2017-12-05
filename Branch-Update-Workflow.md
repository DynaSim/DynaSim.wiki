1. cd to dynasim repo
1. `git checkout master`
1. `git merge debug`
1. Confirm master is production-ready
    - fix conflicts
    - check qsub* permissions are `a+x`
    - add hard copy of MDD
    - remove `demos/devDemos`
    - commit
1. `git checkout dev`
1. `git merge debug`
1. fix conflicts, check qsub* permissions are `a+x`, and commit
1. `git checkout debug`
1. `git merge dev`
1. fix conflicts, check qsub* permissions are `a+x`, and commit
1. `git push --all`