## Overview:
- [Introduction](#introduction)
- [Compilation](#compilation)
- [Multicore computing](#multicore-computing)
- [Cluster computing](#cluster-computing)

***

## Introduction

DynaSim offers several methods for utilizing professional HPC assets. Note that you can use all of the below options *simultaneously* for extremely powerful distributed simulation using only a single command!

1. DynaSim can [compile your simulation code](#compilation) by setting the `compile_flag` to 1.
2. DynaSim can run parallel simulations using [multiple cores on a single computer](#multicore-computing) by setting `parfor_flag` to 1.
3. DynaSim can run parallel simulations using [multiple nodes on a computer cluster](#cluster-computing) by setting `cluster_flag` to 1.

See the [best practices page](https://github.com/DynaSim/DynaSim/wiki/User-Advice-and-Best-Practices#high-performance-computing-optimization) for recommendations on how to optimize your use of HPC assets.

Here is an example model with [parameter variation](https://github.com/DynaSim/DynaSim/wiki/DynaSim-Getting-Started-Tutorial#running-sets-of-simulations-by-varying-model-parameters) to get started using the HPC options of DynaSim:
```matlab
eqns='HH.pop';                % predefined Hodgkin-Huxley neuron
vary={'HH','Iapp',[0 10 20]}; % parameter space to explore
```

## Compilation
- How to: set `compile_flag` to 1
- Dependency: MATLAB Coder Toolbox

Simulating large models can be sped up significantly by compiling the
simulation before running it; this is done by automatically compiling the simulation into C code using the MATLAB Coder. DynaSim makes this easy to do using the
`compile_flag` option in `dsSimulate`. Note: compiling the model can
take several seconds to minutes; however, it only compiles the first time
it is run and is significantly faster on subsequent runs.

To see the effects of running a local simulation with compilation:
```matlab
tic
data=dsSimulate(eqns, 'compile_flag',1);
toc
% Now run again:
tic
data=dsSimulate(eqns, 'compile_flag',1);
toc
```

To combine compilation and [multicore parallelization](#multicore-computing) to maximize computational speed locally:
```matlab
data=dsSimulate(eqns, 'compile_flag',1, 'parfor_flag',1, 'vary', vary);
dsPlot(data);
```

To run a set of simulations [on a cluster](#cluster-computing) with compilation:
```matlab
dsSimulate(eqns, 'save_data_flag',1, 'study_dir','demo_cluster_4','compile_flag',1,...
                 'vary',vary, 'cluster_flag',1, 'overwrite_flag',1, 'verbose_flag',1);
```

## Multicore Computing
- How to: set `parfor_flag` to 1
- Dependency: MATLAB Parallel Processing Toolbox

DynaSim can automatically use `parfor` from the MATLAB Parallel Processing Toolbox in order to run multiple simulations in parallel on the same machine. An example:
```matlab
data = dsSimulate(eqns, 'tspan',[0 250], 'vary',vary, 'parfor_flag',1);
```

## Cluster Computing
- How to: set `cluster_flag` to 1
- Dependency: you must be running MATLAB on a cluster node with Sun Grid Engine software (i.e., recognizing the `qsub` command).

Users are advised to check whether their institution has a Linux [cluster](https://en.wikipedia.org/wiki/Computer_cluster)/supercomputer.

DynaSim creates m-files called 'jobs' that run `dsSimulate` for one or
more simulations. Jobs are saved in automatically-created folders in '~/batchdirs/<study_dir>' and are
submitted to the cluster queue using the Sun Grid Engine command `qsub`. 
Standard out and error logs for each job are saved in ~/batchdirs/<study_dir>/pbsout.

The following cluster examples can be executed from any type of node/computer on the cluster, including 'login' nodes:

Run three simulations in parallel jobs and save the simulated data:
```matlab
dsSimulate(eqns, 'save_data_flag',1, 'study_dir','demo_cluster_1',...
                 'vary',vary, 'cluster_flag',1, 'overwrite_flag',1, 'verbose_flag',1);
```

Tips for checking job status from within Matlab:
```
!qstat -u <YOUR_USERNAME>
!cat ~/batchdirs/demo_cluster_1/pbsout/sim_job1.out
```

Once simulations are finished, you can load and plot the data as before:
```matlab
data = dsImport('demo_cluster_1');
dsPlot(data);
```

To run a cluster simulation but also save plotted data:
```matlab
dsSimulate(eqns, 'save_data_flag',1, 'study_dir','demo_cluster_2',...
                   'vary',vary, 'cluster_flag',1, 'overwrite_flag',1, 'verbose_flag',1,...
                   'plot_functions',@dsPlot);
!cat ~/batchdirs/demo_cluster_2/pbsout/sim_job1.out
```

To run a cluster simulation, save multiple plots, AND pass custom options to each plotting function:
```matlab
dsSimulate(eqns, 'save_data_flag',1, 'study_dir','demo_cluster_3',...
                   'vary',vary, 'cluster_flag',1, 'overwrite_flag',1, 'verbose_flag',1,...
                   'plot_functions',{@dsPlot,@dsPlot},...
                   'plot_options',{{},{'plot_type','power'}});
!cat ~/batchdirs/demo_cluster_3/pbsout/sim_job1.out
```

Post-simulation analyses can be performed similarly by passing
analysis function handles and options using `analysis_functions` and
`analysis_options` in calls to `dsSimulate`.

Note: options will be passed to plot and analysis functions in the order
given. You can pass handles and options for any built-in, pre-packaged,
or custom functions.

Multiple simulations can be grouped into a single cluster job using the `sims_per_job` option. Grouping simulations into a single job saves time by reducing the number of times Matlab must be started. This is beneficial any time that the simulation run time exceeds the Matlab startup time. See `dsSimulate` help in the [Function Reference](https://dynasim.github.io/docs/function_reference/) for more information.