## Managing model files

- Store all model files in a single directory. If using predefined mechanisms or populations from the default library, copy all files from the `DynaSim/models` directory into that directory.
- Execute calls to `dsSimulate` from that working directory.

## Batch Cluster Simulation

* solver='rk1'
* downsample_factor=10
* compile_flag=1
* parallel_flag=1
* one_solve_file_flag=1
* sims_per_job=10

more option notes:
* set 'compile_flag' = 1 to compile m-files to executable for speed
* set 'sims_per_job' > 1 to reduce proportional time spent starting matlab
* use built-in solver for adaptive time steps
* make your startup.m file is as minimal as possible to reduce service unit time wasted on matlab startup

## Miscellaneous
* Naming Convention for Connections: Post_Pre_VariableName
* Some versions of Hodgkin Huxley equations can divide by 0.  This may be remedied by changing from the alpha/beta notation to the inf/tau version or visa versa.