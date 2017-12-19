If you want to use your own models/mechanisms, you may put them inside the `models/personal` folder inside the DynaSim folder, or inside any folder on the [MATLAB path](https://www.mathworks.com/help/matlab/matlab_env/what-is-the-matlab-search-path.html).

Search order for DynaSim mechanisms:
1. current directory, AKA "working directory" of MATLAB
1. `models` directory of DynaSim
1. all subdirectories of `models` of DynaSim (recursively)
1. the rest of the MATLAB path

For best practices in managing your model/mechanism files, [see the Best Practices page](https://github.com/DynaSim/DynaSim/wiki/User-Advice-and-Best-Practices#managing-model-files).