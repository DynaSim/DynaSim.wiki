## Overview
- Strive for backwards compatibility anytime you change the API (application programming interface)!
- Test Octave compatibility with new features. Or block the for octave if they don't work (check `reportUI`).
- Add an empty folder to dynasim directory called '_dev' that is ignored by git, but that triggers developer outputs.
- Changes to many files in the codebase might be accelerated by using Atom, or using Codacy and writing our own patterns.
- Always put `rethrow(err)` in a try...catch block. This enables using `dbstop if error` for debugging.
- Put your personal use files that won't be synced to github in '_ignore'
- Reopen old closed issues instead of making new ones
- If commit references an issue, make the first line of the message "#XXX Max 50 char summary" followed by more explanation as needed on subsequent lines.
    - Here is some advice on [how to write a good commit message](https://chris.beams.io/posts/git-commit/)
- Use `fileparts2` instead of `fileparts`. Use `..` instead of `fileparts` for parent directory.
- Use `getAbsolutePath(thePath)` instead of `fullfile(pwd, thePath)` to avoid double pwd concatenation bugs
- use `mfileFnName` instead of `mfilename` to allow for package support
- [Update git version on cluster for easier use of submodules](https://github.com/DynaSim/DynaSim/wiki/Dev-Git-FAQ-and-Tips)
- Use 'X.mech' for mechanism files instead of 'X.txt'

## Naming Conventions
- User functions are camelCase with no underscore.
- Utility functions are currently inconsistent; should be camelCase; some are currently lowercase or lower_case
- Options are lower_case with underscore.

## Branches
- Name your feature branches after both the Issue # they're related to and a tiny explanation of the content. Some good examples include `iss59_md_plotting_framework` and `iss90_one_file_mode_for_parallel`.
    - If you don't know what "feature branches" means, see [Dev contribution using GitHub](https://github.com/DynaSim/DynaSim/wiki/Dev-contribution-using-GitHub).

## Unit Testing
- [Documentation on Class-Based Matlab Unit Testing](https://www.mathworks.com/help/matlab/class-based-unit-tests.html)
- [Unit Testing Function Template](https://github.com/DynaSim/DynaSim/wiki/Unit-Testing-Function-Template)
- Automatic Unit Test Data Creation
    - flag name: `auto_gen_test_data_flag`
    - mat file name: `fnName_autogen_hash.mat`

- If function makes figures or saves data, function should permit last 2 arguments to be `'xUnit',1` to enable unit testing mode that changes behavior, eg suppresses data saving
    * Example code:
    ```
    if strcmp(varargin{end-1},'xUnit') && varargin{end}==1
      output = struct('eachOutput',eachOutput, 'pathsToSavedDataVar',pathsToSavedDataVar, 'localfunctions',localfunctions);
    end
    ```
- If function has [nested](https://www.mathworks.com/help/matlab/matlab_prog/nested-functions.html) or [local](https://www.mathworks.com/help/matlab/matlab_prog/local-functions.html) functions
    - Convert/make all nested functions into local functions (doesn't share any scope/variables with main function)
        - This also enables cutting and pasting of local function into separate function file at any time
  - In unit testing mode, if pass empty arguments to function, that function should return the local function handles without evaluating the function
    - If needed to differentiate from normal behavior, main function should permit last 2 arguments to be {'xUnit', 1} to enable unit testing mode
    - [`localfunctions`](https://www.mathworks.com/help/matlab/ref/localfunctions.html) is a function that returns handles to all [local functions](https://www.mathworks.com/help/matlab/matlab_prog/local-functions.html)
    * Example Code:
    ```
    if isempty(eachArg)
      output = struct('eachOutput',[], 'localfunctions',localfunctions);
      return
    end
    ```