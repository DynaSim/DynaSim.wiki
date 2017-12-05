1. cd to dynasim repo: `cd "path/to/repo"`
1. Update master from debug
    - `git checkout master`
    - `git merge debug`
    - Confirm master is production-ready
        - fix conflicts
        - check qsub* permissions are `a+x`
        - add hard copy of MDD
        - remove `demos/devDemos`
        - commit
1. Update dev from debug
    - `git checkout dev`
    - `git merge debug`
    - fix conflicts, check qsub* permissions are `a+x`, and commit
1. Update debug from updated dev
    - `git checkout debug`
    - `git merge dev`
    - fix conflicts, check qsub* permissions are `a+x`, and commit
1. Push all changes: `git push --all`