Sometimes it is desirable to manually inject code into a solve file after it has been automatically created. One would then reuse this file for different simulation runs.

## Tips
- If duplicating the `study_dir` and renaming it, remove the `studyinfo.mat` file to avoid sim files being saved in the old `study_dir`.
- If using `one_solve_file_flag`, the solve file may have a suffix with the number of sims. This should be modified to fit the new number of sims
- If using 'one_solve_file_flag' with 'mex_flag', make a new mex file for each set of simulations with a different number of sims from the vary