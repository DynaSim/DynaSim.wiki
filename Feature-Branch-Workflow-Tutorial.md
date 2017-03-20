# Feature Branch Workflow Tutorial

### Intro
- First check [Dev Best Practices Page](https://github.com/DynaSim/DynaSim/wiki/Dev-Advice,-Best-Practices,-and-Style-Guide) to learn the purpose of each branch

- This is a tutorial for how to contribute new code to DynaSim using branches in
  the "original repo" at
  [https://github.com/dynasim/dynasim](https://github.com/dynasim/dynasim), NOT
  branches in forks. This workflow is identical to the "Feature Branch Workflow"
  explained here: [Atlassian Feature Branch Workflow
  tutorial](https://www.atlassian.com/git/tutorials/comparing-workflows#feature-branch-workflow).
  If one only considers branches on the original repo, this is also identical to
  the "GitHub Flow" model: [GitHub Flow
  tutorial](https://guides.github.com/introduction/flow/)

- For the core DynaSim group, we can practice using a test repo I've created:
  [https://github.com/asoplata/testrepo001](https://github.com/asoplata/testrepo001).

- This workflow should be followed for ALL CODE CHANGES, that means EVERYTHING:
  documentation, bug fixes, new features, EVERYTHING.

- This tutorial assumes:
    - You are an official Collaborator of the original GitHub repo
    - You are NOT using Windows, but instead Mac or Linux. I cannot help you if
      you want to use the [Windows GitHub Desktop
      program](https://desktop.github.com/), but I've heard it can be good and
      intuitive. This will still be helpful if you're trying to understand
      what's going on under the hood.
    - You have basic familiarity with the command line/Terminal, e.g. "cd",
      "ls", etc.
    - You have basic familiarity with git. I will still provide all the commands
      you need, but I won't be explaining WHAT a branch is, etc.

- Upon manuscript publication of DynaSim, aka "Version 1.0", this tutorial
  will become deprecated, as the recommended way to contribute will become the
  more scalable "Forking Workflow" explained here:
  [Atlassian Forking Workflow
  tutorial](https://www.atlassian.com/git/tutorials/comparing-workflows#forking-workflow)
  and here [Blog post on Fork and Pull Request
  Workflow](https://gist.github.com/Chaser324/ce0505fbed06b947d962). Eventually
  I'll write a tutorial for doing it this way, and you are free to do the
  Forking Workflow if you so choose.

- Note that there are many, many resources and tutorials online for both of
  these workflows, and the difference in workflows is more a continuum than it
  is discrete; more simply, there probably infinitely many variations of these
  workflows. IMHO the quality of said online tutorials varies GREATLY, and
  many of them assume very different levels of familiarity with git. [The
  original Git developers have an online "book" that is decent for learning
  Git](https://git-scm.com/), and while it can be too detail-oriented sometimes,
  some explanations are really good. Atlassian's guides mentioned above are also
  good.

### Before we begin (setup)

- On your own computer, install Git, and on the GitHub website, make a GitHub
  account. This will not be covered here, but feel free to contact me if you
  want help doing this.
    - Once you've done this, I highly recommend [setting up SSH keys to use with
      your GitHub
      account](https://help.github.com/articles/connecting-to-github-with-ssh/),
      so that you don't have to frequently enter your username and password.
    - A useful but completely optional tool is [GitHub's "hub"
      repo](https://github.com/github/hub) which adds some "syntactic sugar" to
      many git commits, thereby making the user interface a little more
      friendly.
- On your own computer, switch to the directory you want the code to be in, and
  "clone" the repo you want to work on. For the purposes of the core DynaSim
  group, I've made a test repo that we can all play around with:
  [https://github.com/asoplata/testrepo001](https://github.com/asoplata/testrepo001).
  Clone the repo using one of the following commands (note the ".git" at the end):

```{bash}
git clone https://github.com/asoplata/testrepo001.git
# Use below only if you've setup an SSH key
git clone git@github.com:asoplata/testrepo001.git
```

### Workflow

#### Short version (Long version below)

1. On GitHub website, See if Issue already exists.
2. On GitHub website, make new Issue.
3. On your own computer, create and switch to Issue-specific branch using the
   following command:
    ```{bash}
    # The "-b" option creates the branch, and checkout switches to it
    git checkout -b iss004_source_<your first name>
    ```

4. On your own computer, Set GitHub servers to track your new branch using the
   following command:
     ```{bash}
     # Note the word "origin"
     git push --set-upstream origin iss004_source_<your first name>
     ```

5. On your own computer, write code.
6. On your own computer, "add" changed files to the "stage" so that they will
   be committed using one of the following commands:
     ```{bash}
     # You can add individual files to the staging area...
     git add derp.txt
     # ...or use bash shell wildcards for multiple files...
     git add *.txt
     # ...or just use the RECURSIVE --all option to stage all files with changes in
     # all directories and subdirectories, which I prefer since it's lazy.
     git add --all
     ```

7. On your own computer, make a commit using the following command:
     ```{bash}
     git commit
     # Once you've committed, but before you've pushed that commit, if you want to
     # change a previous commit, you can just:
     git commit --amend
     ```

8. On your own computer, push your branch's commits to the GitHub servers using
   the following command:
     ```{bash}
     git push origin
     ```

9.  Repeat Steps 5-7 ad nauseum.
10. On your own computer, double check that your commits are pushed to GitHub.
11. On the GitHub website, open a Pull Request.
12. Wait for other people to code review.
13. On your own computer, push more commits if the PR can't be merged, or you
    want to add more code.
14. On the GitHub website, merge the PR.
15. On your own computer, bring your own copy of the repo up to date with
    GitHub's using the following command
     ```{bash}
     git pull
     ```

16. Cleanup: On the GitHub website, delete the branch, and on your own computer,
    delete your copy of the branch using the following command:
     ```{bash}
     git branch -d iss004_source_<your first name>
     ```

17. Done!

#### Long version

1. On the GitHub website, check the [DynaSim Issues
   pages](https://github.com/DynaSim/DynaSim/issues) to see if anyone else
   has already suggested the change you're trying to make!
    - There are already many Issues in the repo, and your idea may be better
      suited as a sub-component of one of the suggested changes (or vice-versa).

2. On the GitHub website, if your Issue is truly novel, make a new Issue that
   FULLY describes what changes you want to make.
    - Do this BEFORE you write any code!
    - Guidelines: I personally think explaining the PROBLEM followed by a
      potential SOLUTION in the Issue description [like Ben's Issue #54
      here](https://github.com/DynaSim/DynaSim/issues/54) is a good description,
      since the problem may stay the same, but someone may suggest a better
      solution, OR you may not have one. **Err on the side of too much
      explanation, rather than too little.**

3. On your own computer, create and switch to an Issue-specific "branch". Let's
   make a new branch called something like `iss004_source_<your first name>` AND simultaneously
   switch to it using the single following command:
    ```{bash}
    # The "-b" option creates the branch, and checkout switches to it
    git checkout -b iss004_source_<your first name>
    ```
    - Note: in Git terminology, switching the current version of the code to a
      branch is called a "checkout".
    - Note: if you have uncommitted/unstaged changes in the current repo, Git
      will tell you to either commit or "stash" your changes before checking out
      another branch.
    - You can do BOTH creation and checkout with one command, below. This will
      create a branch locally, only on your own computer, and so even if you
      make commits to this new branch, no one else will see those commits as of
      right now.

4. On your own computer, inform the GitHub servers of your new branch using the
   following command:
    ```{bash}
    # Note the word "origin"
    git push --set-upstream origin iss004_source_<your first name>
    ```
    - The correct way to say it is to "set the new branch to track the origin's
      (origin is essentially the name of the GitHub server) copy of your remote
      branch (remote is your computer's copy of the server's copy of the repo
      and its branches), oh and push at the same time", but this is insane,
      alien-language that only a PhD computer scientist could love. The
      important thing is you're telling the world that your branch exists!
    - This can be done with a single command, and you do not have to have commit
      any code in the branch before doing this:
    - Note that the branch may not show up on the GitHub website until you've
      actually made commits in it.

5. On your own computer, write code to solve a particular objective or
   sub-objective of your Issue.
6. On your own computer, prepare your code for a commit/snapshot by "adding" the
   files containing your changes to the "stage aka staging area aka index aka
   cache" using one of the following commands:
    ```{bash}
    # You can add individual files to the staging area...
    git add derp.txt
    # ...or use bash shell wildcards for multiple files...
    git add *.txt
    # ...or just use the RECURSIVE --all option to stage all files with changes in
    # all directories and subdirectories, which I prefer since it's lazy.
    git add --all
    ```
   - Note that it is totally fine to "add" already-tracked/already-added files
     that don't have any changes in them, since Git will intelligently not add
     more copies of them. Conversely, if you do NOT "add" a file with changes,
     those changes will NOT be included in the commit.
   - Let's say you add some code to the file "derp.txt". You can add individual
     or many files easily using the code below.

7. On your own computer, make a commit and add a commit message with the
   following command:
    ```{bash}
    git commit
    # Once you've committed, but before you've pushed that commit, if you want to
    # change a previous commit, you can just:
    git commit --amend
    ```
    - Commit Message Guidelines:
        - The first line in a commit message must be less than 50 characters, or
          it won't display correctly on the GitHub website. Make it BRIEF.
        - After an empty line after the first line, you can write a longer
          description of what's in the commit using lines up to 72 characters
          long.
        - You can also take advantage of GitHub hyperlinking in commit messages
          trivially, like "This commit solves the first major problem of Issue
          #4" [as discussed here on
          GitHub](https://help.github.com/articles/autolinked-references-and-urls/).
          The Issue's page will then automatically reference your specific
          commit! If you're done, you can even close issues by simply including
          "Close Issue #4" etc. in the commit information! Note: this will only
          work after you've pushed your commit to the GitHub servers.
    - Committing Guidelines:
        - Preferences for doing many small commits or a few large commits vary, I
          prefer the former since they are more easily broken up. Just make sure
          your commits are understandable! Again, err on the side of describing
          them too much, rather than too little.
    - Note that after this, your commit still only exists on your own
      computer, and NOT on GitHub/the internet.

8. On your own computer, push your branch's commits to the GitHub servers (aka
   "origin" if you did everything the default way), meaning THEIR copy of your
   custom branch, via the following command:
    ```{bash}
    git push origin
    ```

9. Repeat Steps 5-7 ad nauseum.
    - Note that you do NOT have to push after every commit, but can instead wait
      until you've finished writing your new code.

10. On your own computer, if you feel you're done with that branch's new code,
    double-check that it's pushed to GitHub.

11. On the GitHub website, make/open a Pull Request.
    - The "base" (aka base branch) dropdown menu should say the "master" branch:
      this is what you're pulling/merging INTO.
    - The "compare" (aka head branch) dropdown menu should say your new custom
      branch name that you've been working on: this is what you're
      pulling/merging FROM.
    - Add a Pull Request message in the box. I would, at minimum, add something
      like "Resolves Issue #4" etc., such that, when it is merged into the
      "master" branch, the GitHub Issue will automagically be closed!

12. Wait some time (Question: how long???) before merging the PR yourself, or
    better yet consider assigning someone to give it a code review/look over the
    changes.

13. On your (respectively, their) local computer, if you (or someone else)
    decide you want to make more commits to the branch, feel free to do so: the
    GitHub Pull Request will automatically show those commits.
    - If your Pull Request compare branch (here, your custom branch) has
      conflicts with the base branch (here, the "master" branch) and cannot be
      automatically merged into the base branch, you need to simply make more
      commits/change code until it can be merged.
        - Figuring out what code changes need to be done in order to enable this
          merge is nontrivial, and will not be covered here.
        - This can arise from if there have been major changes to "master" since
          beginning your branch, or many other reasons. If major changes to
          "master" are the culprit, there are many possible solutions to getting
          your custom branch back in a merge-able state, like merging the
          current master branch into your custom branch and checking that your
          code still works, or merging from master and rebasing your commits
          (rewriting the history) such that your changes look like they were
          done on the most recent version of master in a much shorter span of
          time, etc. Tread carefully, and consult others about this.

14. On the GitHub website, once you're happy with your feature, GitHub says your
    branch "has no conflicts with the base branch", and no one else objects to
    your code, hit "Merge pull request" and "Confirm merge" on the website. The
    code is now in "master" branch! Hooray!

15. On your own computer, synchronize your copy of the repo with that of
    GitHub's servers via the following command:
    ```{bash}
    git pull
    ```

16. Cleanup: On the GitHub Pull Request page, there will now be an option for
    "Delete branch": click it so that the branch is not still tracked by the
    GitHub servers. Then, on your own computer, switch to the master branch via
    `git checkout master`, and delete your custom branch from your own computer
    via the following command:
    ```{bash}
    git branch -d iss004_source_<your first name>
    ```
    - Note that this is NOT deleting your history!!! The history of your branch
      is still included in the overall history, and you can still see if you run
      "git log --decorate". The history of your branch will be there in the Git
      history for all eternity (unless you choose to remove the history using
      "rebase"), and you can safely delete it from both the website and your
      computer.

17. Done!