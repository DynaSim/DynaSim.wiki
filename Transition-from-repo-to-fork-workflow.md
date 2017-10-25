Here’s how to transition from the old repo workflow to a fork workflow:

1) Go to GitHub dynasim project: https://github.com/DynaSim/DynaSim
2) Click on fork in upper right corner
3) copy your fork repo name: https://github.com/userName/DynaSim.git

4) open up terminal

5) In your local, rename your origin remote to upstream
    `git remote rename origin upstream`

6) Add a new origin
    `git remote add origin https://github.com/userName/DynaSim.git`

New workflow:
1) make an issue on github

2) make a feature branch in your fork
    `git checkout -b <new branch name>`

3) do normal commits on branch and push changes to origin
    `git push origin`

4) merge changes into dev on origin

5) pull request on github

6) once accepted and in general to keep updated, update your fork from upstream and push to origin
    `git pull upstream <branch>`
    `git push origin <branch>`
		note: branch is optional if desired branch is checked out

7) delete fork feature branch when done
    `git push --delete origin <branch name>`