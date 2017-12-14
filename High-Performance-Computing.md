## Overview:
- [Introduction](#introduction)
- [Multicore computing](#multicore-computing)
- [Cluster computing](#cluster-computing)
- [Compilation](#compilation)

***

## Introduction

DynaSim offers several methods for utilizing professional HPC assets. Note that you can use all of the below options *simultaneously* for extremely powerful distributed simulation using only a single command!

1. DynaSim can compile your simulation code as discussed [below](#compilation).
2. DynaSim can run parallel simulations using [multiple cores on a single computer](#multicore-computing) by setting `parallel_flag` to 1.
3. DynaSim can run parallel simulations using [multiple nodes on a computer cluster](#cluster-computing) by setting `cluster_flag` to 1.

See the [best practices page](https://github.com/DynaSim/DynaSim/wiki/User-Advice-and-Best-Practices#high-performance-computing-optimization) for recommendations on how to optimize your use of HPC assets.

Here is an example model with parameter variation to get started using the HPC options of DynaSim:
```
eqns='HH.pop';                % predefined Hodgkin-Huxley neuron
vary={'HH','Iapp',[0 10 20]}; % parameter space to explore
```

## Compilation
- How to: set `compile_flag` to 1
- Dependencies: MATLAB Coder Toolbox

Simulating large models can be sped up significantly by compiling the
simulation before running it; this is done by automatically compiling the simulation into C code using the MATLAB Coder. DynaSim makes this easy to do using the
`compile_flag` option in `dsSimulate`. Note: compiling the model can
take several seconds to minutes; however, it only compiles the first time
it is run and is significantly faster on subsequent runs.

To see the effects of running a local simulation with compilation:
```
tic
data=dsSimulate(eqns, 'compile_flag',1);
toc
% Now run again:
tic
data=dsSimulate(eqns, 'compile_flag',1);
toc
```

Combine compilation and [multicore parallelization](#multicore-computing) to maximize computational speed locally:
```
data=dsSimulate(eqns, 'compile_flag',1, 'parallel_flag',1, 'vary', vary);
dsPlot(data);
```

Run a set of simulations [on a cluster](#cluster-computing) with compilation:
```
dsSimulate(eqns, 'save_data_flag',1, 'study_dir','demo_cluster_4','compile_flag',1,...
                 'vary',vary, 'cluster_flag',1, 'overwrite_flag',1, 'verbose_flag',1);
```

## Multicore Computing
PARALLEL COMPUTING USING MULTIPLE CORES

How to: set `parallel_flag` to 1

Requirement: Parallel Processing toolbox

Use `parfor` from the Parallel Processing Toolbox in order to run multiple simulations in parallel:
```
data=dsSimulate(eqns, 'tspan',[0 250], 'vary',vary, 'parallel_flag',1);
```

## Cluster Computing
RUNNING SIMULATIONS ON A COMPUTER CLUSTER

Users are advised to check whether their institution has a linux [cluster](https://en.wikipedia.org/wiki/Computer_cluster)/supercomputer. If not, users may get a [free allocation](https://www.nsgportal.org/gest/reg.php) on the [Neuroscience Gateway (NSG)](http://www.nsgportal.org/). The "NSG, a resource for the neuroscience community, is funded by current and past grants from the US National Science Foundation, the US National Institute of Health, and the UK Biotechnology and Biological Sciences Research Council."

DynaSim creates m-files called jobs that run `dsSimulate` for one or
more simulations. Jobs are saved in ~/batchdirs/<study_dir> and are
submitted to the cluster queue using the Sun Grid Engine command `qsub`. 
Standard out and error logs for each job are saved in ~/batchdirs/<study_dir>/pbsout.

How to: set `cluster_flag` to 1

Requirement: you must be running Matlab on a cluster node with Sun Grid Engine (i.e., recognizing the `qsub` command).

Execute the following cluster examples from a login node:

Run three simulations in parallel jobs and save the simulated data:
```
dsSimulate(eqns, 'save_data_flag',1, 'study_dir','demo_cluster_1',...
                 'vary',vary, 'cluster_flag',1, 'overwrite_flag',1, 'verbose_flag',1);
```
Tips for checking job status from within Matlab:
```
!qstat -u <YOUR_USERNAME>
!cat ~/batchdirs/demo_cluster_1/pbsout/sim_job1.out
```
Once simulations are finished, you can load and plot the data as before:
```
data=dsImport('demo_cluster_1');
dsPlot(data);
```

Repeat but also save plotted data:
```
dsSimulate(eqns, 'save_data_flag',1, 'study_dir','demo_cluster_2',...
                   'vary',vary, 'cluster_flag',1, 'overwrite_flag',1, 'verbose_flag',1,...
                   'plot_functions',@dsPlot);
!cat ~/batchdirs/demo_cluster_2/pbsout/sim_job1.out
```

Save multiple plots and pass custom options to each plotting function:
```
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

Multiple simulations can be grouped into a single cluster job using the `sims_per_job` option. Grouping simulations into a single job saves time by reducing the number of times Matlab must be started. This is beneficial any time that the simulation run time exceeds the Matlab startup time. See `dsSimulate` help in the [Function Reference](https://dynasim.github.io/docs/) for more information.

