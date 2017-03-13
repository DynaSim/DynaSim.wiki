1. Add an empty folder to dynasim directory called '_dev' that is ignored by git, but that triggers developer outputs
2. Changes to many files in the codebase might be accelerated by using Codacy and writing our own patterns.
3. Good tutorial on git checkout/revert/reset: https://www.atlassian.com/git/tutorials/undoing-changes.
4. Always put `rethrow(err)` in a try...catch block. This enables using `dbstop if error` for debugging.
5. Put your personal use files that won't be synced to github in '_ignore'