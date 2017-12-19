The search order for two DynaSim mechanism files with the same name is (using [`dsLocateModelFiles()`](https://dynasim.github.io/docs/function_reference/functions/internal/dsLocateModelFiles.html)):
1. current directory, AKA "working directory" of MATLAB
1. `models` directory of DynaSim
1. all subdirectories of `models` of DynaSim (recursively)
1. the rest of the MATLAB path