
Contents:
- [Parallel computing](#parallel-computing)
- [Cluster computing](#cluster-computing)
- [Compilation](#compilation)
- [Tips for efficient simulation](#tips)

Prepare PING model:
```
% define equations of cell model (same for E and I populations)
eqns='dv/dt=Iapp+@current+noise*randn(1,N_pop); Iapp=0; noise=0';

% create DynaSim specification structure
s=[];
s.populations(1).name='E';
s.populations(1).size=80;
s.populations(1).equations=eqns;
s.populations(1).mechanism_list={'iNa','iK'};
s.populations(1).parameters={'Iapp',5,'gNa',120,'gK',36,'noise',40};
s.populations(2).name='I';
s.populations(2).size=20;
s.populations(2).equations=eqns;
s.populations(2).mechanism_list={'iNa','iK'};
s.populations(2).parameters={'Iapp',0,'gNa',120,'gK',36,'noise',10};
s.connections(1).direction='I->E';
s.connections(1).mechanism_list={'iGABAa'};
s.connections(1).parameters={'tauD',10,'gSYN',.1};
s.connections(2).direction='E->I';
s.connections(2).mechanism_list={'iAMPA'};
s.connections(2).parameters={'tauD',2,'gSYN',.1};
```

## parallel-computing
PARALLEL COMPUTING USING MULTIPLE CORES

How to: set 'parallel_flag' to 1

Requirement: Parallel Processing toolbox

Use parfor from the Parallel Processing Toolbox in order to speed up larger computations:
```
data=dsSimulate(eqns, 'time_limits',[0 250], 'vary',vary, 'parallel_flag',1);
```

## cluster-computing
RUNNING SIMULATIONS ON A COMPUTER CLUSTER

How to: set 'cluster_flag' to 1

Requirement: you must be logged on to a cluster that recognizes 'qsub'

Execute the following cluster examples from a login node:

Run three simulations in parallel jobs and save the simulated data:
```
eqns='dv/dt=@current+I; {iNa,iK}';
vary={'','I',[0 10 20]};
dsSimulate(eqns, 'save_data_flag',1, 'study_dir','demo_cluster_1',...
                 'vary',vary, 'cluster_flag',1, 'overwrite_flag',1, 'verbose_flag',1);
```
Tips for checking job status:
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
eqns='dv/dt=@current+I; {iNa,iK}';
vary={'','I',[0 10 20]};
dsSimulate(eqns, 'save_data_flag',1, 'study_dir','demo_cluster_2',...
                   'vary',vary, 'cluster_flag',1, 'overwrite_flag',1, 'verbose_flag',1,...
                   'plot_functions',@dsPlot);
!cat ~/batchdirs/demo_cluster_2/pbsout/sim_job1.out
```

Save multiple plots and pass custom options to each plotting function:
```
eqns='dv/dt=@current+I; {iNa,iK}';
vary={'','I',[0 10 20]};
dsSimulate(eqns, 'save_data_flag',1, 'study_dir','demo_cluster_3',...
                   'vary',vary, 'cluster_flag',1, 'overwrite_flag',1, 'verbose_flag',1,...
                   'plot_functions',{@dsPlot,@dsPlot},...
                   'plot_options',{{},{'plot_type','power'}});
!cat ~/batchdirs/demo_cluster_3/pbsout/sim_job1.out
```

Post-simulation analyses can be performed similarly by passing
analysis function handles and options using 'analysis_functions' and
'analysis_options'.

Note: options will be passed to plot and analysis functions in the order
given. You can pass handles and options for any built-in, pre-packaged,
or custom functions.

## compilation
COMPILATION

How to: set 'compile_flag' to 1

Requirement: MATLAB Coder Toolbox

Simulating large models can be sped up significantly by compiling the
simulation before running it. DynaSim makes this easy to do using the
'compile_flag' option in dsSimulate. Note: compiling the model can
take several seconds to minutes; however, it only compiles the first time
it is run and is significantly faster on subsequent runs.

Run local simulation with compilation:
```
tic
data=dsSimulate(s, 'compile_flag',1);
toc
% Now run again:
tic
data=dsSimulate(s, 'compile_flag',1);
toc
```

Combine compilation and parallelization to maximize computational speed locally:
```
vary={'E','Iapp',[0 10 20]};
data=dsSimulate(s, 'compile_flag',1, 'parallel_flag',1, 'vary', vary);
dsPlot(data);
```

Run a set of simulations on cluster with compilation:
```
dsSimulate(eqns, 'save_data_flag',1, 'study_dir','demo_cluster_4','compile_flag',1,...
                 'vary',vary, 'cluster_flag',1, 'overwrite_flag',1, 'verbose_flag',1);
```

## tips
Tips for efficient simulation

```
downsample_factor=10; % downsampling saves time by recording fewer time points
compile_flag=1;       % takes longer to compile on 1st run; faster on subsequent runs
                      % Note: compilation is most beneficial when Npop>1.
solver='euler';       % Euler integration requires fewer calculations than 4th-order Runge Kutta
dt=.01;               % increase time step as long as solution converges

eqns='dv/dt=@current+10; {iNa,iK}';

% run and compile MEX file
data=dsSimulate(eqns,'vary',[],'downsample_factor',downsample_factor,...
  'compile_flag',compile_flag,'solver',solver,'dt',dt);
dsPlot(data);
```

For sets of simulations:
- multinode (on a cluster): cluster_flag=1;
- multicore (local simulation): parallel_flag=1;
