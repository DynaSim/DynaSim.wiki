## Managing model files

- Store copies of all files for a given model in a single directory and execute calls to `dsSimulate` from that working directory.
  - If the model contains many files and the files are located in a folder hierarchy, use one of the techniques from section 3 of the [installation instructions](https://github.com/DynaSim/DynaSim/wiki/Installation) to add your model folder to the matlab path.
- Store commonly used models in the `models/personal` directory
  - Alternatively, on Linux and Mac OS, one can make a [symbolic link](https://en.wikipedia.org/wiki/Symbolic_link) using [`ln -s source target`](http://man7.org/linux/man-pages/man1/ln.1.html) and store the files elsewhere. This is useful if one's models are stored inside of a separate git repository.
- Manage versions using [git](https://git-scm.com/) with cloud sync to [github](https://github.com/) or [gitlab](https://gitlab.com/)

## High Performance Computing Optimization
Recommended cluster parameter values to start with:
* _solver_ = 'rk2'
* _dt_ = .01 [ms]
* _downsample_factor_ = 1/dt (note: must define dt first or assume default of 0.01 ms)
* _compile_flag_ = 1
* _parallel_flag_ = 1
* _one_solve_file_flag_ = 1
* _sims_per_job_ = 10

more option notes:
* set _compile_flag_ = 1 to compile m-files to binary for speed
* set _sims_per_job_ > 1 to reduce proportional time spent starting matlab
* use built-in solver for adaptive time steps
* make your startup.m file is as minimal as possible to reduce service unit time wasted on matlab startup

For more information, see [dsSimulate](https://dynasim.github.io/docs/function_reference/functions/dsSimulate.html) documentation.

TODO


For running one or more simulations, consider adjusting these simulator options:
```
downsample_factor=10; % downsampling saves time by recording fewer time points
solver='euler';       % Euler integration requires fewer calculations than 4th-order Runge Kutta
dt=.01;               % you can increase time step as long as solution converges
compile_flag=1;       % takes longer to compile on 1st run; faster on subsequent runs
                      % Note: compilation is most beneficial when Npop>1.

data=dsSimulate(eqns,'vary',[],'downsample_factor',downsample_factor,...
  'compile_flag',compile_flag,'solver',solver,'dt',dt);
dsPlot(data);
```

## Miscellaneous
* Naming Convention for Connections: Post_Pre_VariableName
* Some versions of Hodgkin Huxley equations can divide by 0.  This may be remedied by changing from the alpha/beta notation to the inf/tau version or visa versa.