## Overview:
- [Tips for efficient simulation](#tips-for-efficient-simulation)
- [Parallel computing](#parallel-computing)
- [Cluster computing](#cluster-computing)
- [Compilation](#compilation)

***

Prepare model specification:
```
eqns='HH.pop';                % predefined Hodgkin-Huxley neuron
vary={'HH','Iapp',[0 10 20]}; % parameter space to explore
```

## Tips for Efficient Simulation
[Best practices](https://github.com/DynaSim/DynaSim/wiki/User-Advice-and-Best-Practices#batch-cluster-simulation)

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

Using compilation is often advantageous, as discussed [below](#compilation).

For sets of simulations, DynaSim offers options for running them in parallel using either
- [Multiple cores on a single computer](#parallel-computing) by setting `parallel_flag` to 1.
- [Multiple nodes on a computer cluster](#cluster-computing) by setting `cluster_flag` to 1.

## Parallel Computing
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

## Compilation
COMPILE MODEL INTO C CODE USING MATLAB CODER

How to: set `compile_flag` to 1

Requirement: MATLAB Coder Toolbox

Simulating large models can be sped up significantly by compiling the
simulation before running it. DynaSim makes this easy to do using the
`compile_flag` option in `dsSimulate`. Note: compiling the model can
take several seconds to minutes; however, it only compiles the first time
it is run and is significantly faster on subsequent runs.

Run local simulation with compilation:
```
tic
data=dsSimulate(eqns, 'compile_flag',1);
toc
% Now run again:
tic
data=dsSimulate(eqns, 'compile_flag',1);
toc
```

Combine compilation and parallelization to maximize computational speed locally:
```
data=dsSimulate(eqns, 'compile_flag',1, 'parallel_flag',1, 'vary', vary);
dsPlot(data);
```

Run a set of simulations on cluster with compilation:
```
dsSimulate(eqns, 'save_data_flag',1, 'study_dir','demo_cluster_4','compile_flag',1,...
                 'vary',vary, 'cluster_flag',1, 'overwrite_flag',1, 'verbose_flag',1);
```
