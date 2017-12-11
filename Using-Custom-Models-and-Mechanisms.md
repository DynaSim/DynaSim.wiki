If you want to use your own models/mechanisms, you may put them inside the `models/personal` folder inside the DynaSim folder, or inside any folder on the [MATLAB path](https://www.mathworks.com/help/matlab/matlab_env/what-is-the-matlab-search-path.html).

Search order for DynaSim mechanisms:
1. current directory
1. x
1. y

### Recommended Practice
store copies of all files for a given model in a single directory and execute calls to `dsSimulate` from that working directory. If the model contains many files and the files are located in a folder hierarchy, use one of the techniques from section 3 of the [installation instructions](https://github.com/DynaSim/DynaSim/wiki/Installation) to add your model folder to the matlab path.

Alternatively, on Linux and Mac OS, one can make a symbolic link using `ln -s source target` and store the files elsewhere. This is useful if one's models are stored inside of a separate git repository.