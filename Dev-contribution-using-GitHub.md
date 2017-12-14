## "Fork-and-Pull" Model
- We use the standard Fork-and-Pull Git/GitHub model for development. Put simply, you, a developer, 
    1. make a personal fork of the [DynaSim repo](https://github.com/DynaSim/DynaSim), 
    2. make a new branch specific to *a single feature or bug* and code up your commits, then 
    3. submit a Pull Request to either `debug` or `dev` as listed below.
- Some resources to learn Git include:
    - [The official online Git book](https://git-scm.com/)
    - [Help for GitHub](https://help.github.com/)
- Some resources to learn the Fork-and-Pull model of Git and GitHub include:
    - [A guide from Atlassian](https://www.atlassian.com/git/tutorials/comparing-workflows#forking-workflow)
    - [This gist by Chase Pettit](https://gist.github.com/Chaser324/ce0505fbed06b947d962)

## Branches
- `master` is the "production-ready" branch for the public. Do not commit to it; let the maintainers control it.
- `debug` is the working branch for debugging monthly feature updates. Commit hotfixes and bug fixes to `debug`.
  - Make sure to add new [unit test](https://github.com/DynaSim/DynaSim/wiki/Dev-Advice,-Best-Practices,-and-Style-Guide#user-content-unit-testing) or [`assert`](https://www.mathworks.com/help/matlab/ref/assert.html) statement for each bug.
- `dev` is the working branch for **ALL other changes**! New features merged into dev branch from separate issue branches. In other words, most of your work should be going onto the `dev` branch.
- Branches should be merged monthly according to [this algorithm](https://github.com/DynaSim/DynaSim/wiki/Branch-Merging-Workflow).