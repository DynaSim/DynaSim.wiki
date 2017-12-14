### Frequently Asked Questions

- How to undo git changes?
  - [Use git checkout/revert/reset](https://www.atlassian.com/git/tutorials/undoing-changes).
- How to clean up old branches?
  - To remove remotes from local git that don't exist anymore: `git remote prune origin`
  - (http://railsware.com/blog/2014/08/11/git-housekeeping-tutorial-clean-up-outdated-branches-in-local-and-remote-repositories/)
- How to use Submodules?
  - [Submodules cheat sheet](https://blog.jacius.info/git-submodule-cheat-sheet/)
  - [General comments on submodules](https://github.com/blog/2104-working-with-submodules)
  - [Methods to pull including submodules](http://stackoverflow.com/questions/1030169/easy-way-pull-latest-of-all-submodules)
    - Note: BU SCC cluster git version is 1.7.1, so some commands won't work unless you update git version (see below)
  - [Methods to git clone including submodules](http://stackoverflow.com/questions/3796927/how-to-git-clone-including-submodules)
  - [Converting folder into submodule](https://help.github.com/articles/splitting-a-subfolder-out-into-a-new-repository/)
- How to update cluster git version?
  1. add `module load git/2.6.3` to your ~/.bashrc using command `echo 'module load git/2.6.3’ >> ~/.bashrc`
  a. test:
    ```bash
    [scc2:~]$ git --version
    git version 1.7.1
  
    [scc2:~]$ module list
    No Modulefiles Currently Loaded.
  
    [scc2:~]$ module load git/2.6.3
  
    [scc2:~]$ module list
    Currently Loaded Modulefiles:
      1) git/2.6.3
  
    [scc2:~]$ git --version
    git version 2.6.3
    ```
  2. If, after doing this, still see an error involving "libcurl", run  ``module load libcurl``. Add this to .bashrc with `module load libcurl’ >> ~/.bashrc`
- How to clean git directory?
  - http://stackoverflow.com/questions/5277467/how-can-i-clean-my-git-folder-cleaned-up-my-project-directory-but-git-is-sti/5277575#5277575
- How to completely remove folders / large files from all branches in a git repo? (Note: This will rewrite history)
  - http://stackoverflow.com/questions/10067848/remove-folder-and-its-contents-from-git-githubs-history
  - In particular, use the command: `git filter-branch --index-filter 'git rm -rf --cached --ignore-unmatch DIRECTORY_NAME/' --prune-empty --tag-name-filter cat -- --all`
    - (E.g. use `--index-filter`, not `--tree-filter`)

### Tips and Tricks
- [Git Tips and Tricks](https://git-scm.com/book/en/v1/Git-Basics-Tips-and-Tricks)
- [Use hub for easier CLI github](https://hub.github.com)
- Good tutorial on undoing changes (using git checkout/revert/reset): https://www.atlassian.com/git/tutorials/undoing-changes.
- Tutorial on pruning branches: http://railsware.com/blog/2014/08/11/git-housekeeping-tutorial-clean-up-outdated-branches-in-local-and-remote-repositories/
- Dealing with submodules: see section in (https://github.com/DynaSim/DynaSim/wiki/Developer-Q&A)
- [Saving stash as a patch that can be applied to another branch.](https://stackoverflow.com/questions/2160638/how-can-i-format-patch-with-what-i-stash-away)