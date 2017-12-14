DynaSim makes it easy to combine two or more existing DynaSim models. For instance, if you created a cortical model and someone else created a thalamic model, it is easy to combine them into a larger, thalamocortical model by concatenating their specifications and adding connections between their populations or compartments. This example demonstrates how that can be achieved in DynaSim. The procedure is the same whether cells have one or more compartments and whether networks have one or more populations. This page demonstrates using the `dsCombineSpecifications` function to concatenate the specifications and adding connections between them either manually or using the `dsApplyModifications` function.

Contents:
- [Method 1: manually add connections](#manually-add-connections)
- [Method 2: use `dsApplyModifications` to add connections](#using-dsapplymodifications-to-add-connections)
- [Specifying connectivity matrices](#specifying-connectivity-matrices)
- [Advanced tips](#advanced-tips)

Procedure: load two specifications and connection one or more populations
(or compartments) in one specification to populations (or compartments)
in the other specification.

This procedure can be used to combine any two models (e.g., networks, multi-compartment cells, point
neurons, or any other models). It can be repeated any number of times to combine additional models into a single specification of a larger model.

Start with any two specifications. For instance,
```
s1=dsCheckSpecification('RS.pop'); % load RS specification from default DynaSim library
s2=dsCheckSpecification('FS.pop'); % load FS specification from default DynaSim library
```
Note: `dsCheckSpecification` is used here to load a demo specification from
the DynaSim library; it does not need to be used with any user-defined
specifications that you may have loaded into memory and stored in the variables `s1` and `s2`.

The point neurons, multi-compartment cells, networks, or whatever is 
specified in `s1` and `s2` can be combined into a new, larger model by 
concatenating their specifications and adding connections between 
populations or compartments defined in them.

## Manually add connections

```
s=dsCombineSpecifications(s1,s2);
s.connections(1).direction='RS->FS';               % "RS" and "FS" are population names in "RS.pop" and "FS.pop"
s.connections(1).mechanism_list={'iAMPA','iNMDA'}; % see DynaSim/models for a list of mechanisms in the DynaSim library (e.g., iAMPA.mech, iNMDA.mech)
s.connections(2).direction='FS->RS';
s.connections(2).mechanism_list={'iGABAa'};

vary={'FS->RS.iGABAa','gSYN',[0 1]    % enter "edit iGABAa.mech" to see GABAa parameters
      'RS->FS.iAMPA' ,'gSYN',[0 1]    % enter "edit iAMPA.mech" to see AMPA parameters
      'RS->FS.iNMDA' ,'gNMDA',[0 20]};% enter "edit iNMDA.mech" to see NMDA parameters
simulator_options={'vary',vary,'tspan',[0 1000],'solver','rk1','dt',.01,'verbose_flag',1};

data=dsSimulate(s,simulator_options{:});
dsPlot(data,'plot_type','waveform');
```

## Using `dsApplyModifications` to add connections

```
s=dsCombineSpecifications(s1,s2);
s=dsApplyModifications(s,{'RS->FS','mechanism_list','+(iAMPA,iNMDA)'});
s=dsApplyModifications(s,{'FS->RS','mechanism_list','+iGABAa'});
data=dsSimulate(s,simulator_options{:});
dsPlot(data,'plot_type','waveform');
dsPlot(data,'plot_type','raster');
```

In these examples, each specification contains a point neuron model.
However, the same approach will work using any two specifications. For
instance, if "s1" specifies a thalamic model, and "s2" specifies a
cortical model, then a thalamo-cortical model can be created by following
the same procedure, substituting the names of populations and choosing
the desired connection mechanisms. For Method 1, the index into the
"connections" field will need to be incremented to introduce new elements
if any connections (e.g., between populations or compartments) already 
exist in either "s1" or "s2".

For a more complex example connecting two intra-laminar circuits with 
multi-compartment neurons into a larger, inter-laminar network model, see:
https://github.com/jsherfey/PFC_models/blob/master/PFC_2layers.m

To construct a thalamo-cortical model, specifications from the following
repositories could be similarly combined:
- thalamic model
- cortical model

## Specifying connectivity matrices

using connectivity matrices defined in script:
```
nRS=10;
nFS=2;
netcon=rand(nFS,nRS)<.5; % this can be any matrix with dimensions [N_pre x N_post]
s=dsApplyModifications(s,{'RS','size',nRS});
s=dsApplyModifications(s,{'FS','size',nFS});
s=dsApplyModifications(s,{'FS->RS','netcon',netcon});
data=dsSimulate(s,simulator_options{:});
dsPlot(data,'plot_type','raster');
```

using expressions that evaluate to the appropriate connectivity matrix:
```
s=dsApplyModifications(s,{'FS->RS','netcon','rand(Npre,Npost)<.5'});
data=dsSimulate(s,simulator_options{:});
dsPlot(data,'plot_type','raster');
```

## Advanced tips

Advanced tip: the fastest simulation with a custom connectivity matrix can 
be achieved by specifying the desired custom matrix within the connection
mechanism *.mech file. This can be achieved in three ways: (1) specify the
connectivity using built-in Matlab functions in a single line in the mechanism 
file (e.g., netcon=rand(N_pre,N_post)<prob; prob=.5; in myAMPA.mech), 
(2) creating an external function (e.g., get_connectivity()) that
returns the desired connectivity matrix and using the output to define the
connectivity matrix in the mechanism file (e.g.,
netcon=get_connectivity(N_pre,N_post) in myAMPA.mech), or (3) saving the
matrix to a MAT file and using it to define connectivity in the mechanism
file (e.g., netcon=getfield(load('my_connectivity.mat','netcon')); in
myAMPA.mech). Note: the variable "netcon" can be given any other name in
the custom myAMPA.mech file.

Tips for storing specifications to facilitate combination:
- Specifications stored in MAT file
- Specifications stored in m-file functions
Other tips for working with remixed specifications:
- Rename populations using dsApplyModifications to avoid duplicate names
  e.g.) s=dsApplyModifications(s,{'RS','name','CtxRS'});
- Modify pop size using dsApplyModifications without searching the spec
  e.g.) s=dsApplyModifications(s,{'RS','size',10});
- Modify parameters using dsApplyModifications without searching the spec
  e.g.) s=dsApplyModifications(s,{'RS','Cm',1.2});
- Remove mechanisms (e.g., remove the anomalous rectifier h-current from RS)
  e.g.) s=dsApplyModifications(s,{'RS','mechanism_list','-iAR'});


## Working with model specifications stored in MAT files

Example: (thalamus and cortex specifications stored variable "spec" in MAT files) 
load('thalamus.mat'),'spec'); s1=spec;
load('cortex.mat'),'spec'); s2=spec;

everything else is the same as before.


---

add GitHub wiki example connecting cortical and thalamic models

Comment from Reviewer 3 (Q6):
In Section 2, page 2, line 65, it says "large models can be specified easily from combinations of existing model components" but I don't think it is adequately shown how to do this.

The cortical model can be found here: https://github.com/jsherfey/PFC_models. The thalamic model can be found here: https://github.com/asoplata/ching2010_tcre_dynasim_mechanisms. 

1. download [PFC model](https://github.com/jsherfey/PFC_models)
    - `git clone git@github.com:jsherfey/PFC_models.git`
    - move PFC_models/*.mech files to MODEL_DIR; or, run script and save *.mat
2. download [thalamic model](https://github.com/asoplata/ching2010_tcre_dynasim_mechanisms)
    - `git clone git@github.com:asoplata/ching2010_tcre_dynasim_mechanisms.git`
    - move ching2010_tcre_dynasim_mechanisms/models/*.mech files to MODEL_DIR; or, run script and save *.mat
3. Combine models using one of the following approaches:
    - In Matlab, given two model specifications stored in separate MAT files:
        1. load PFC and thalamic models
        2. add synaptic connection mechanisms
        3. simulate and plot results
        4. open model in GUI, vary parameters
    - In Matlab, given two sets of model files (e.g., *.mech, *.pop) stored in separate model directories (e.g., two repositories)
        1. ...
    - In Matlab, given two m-files defining model specifications for two models

```
Create predefined networks and pops of multicompartment neurons (e.g., support m-file defining multi-compartment specification, and mat-file containing a multi-compartment specification; concatenate structures in dsCheckSpecification).

Simple approach:

Create dsCombineSpecifications(): concatenate pops, cons, and .mechanisms from two specifications
Example: combine my PFC model with Austin's thalamic model
s1=get_thalamus('awake'); % given function: get_thalamus.m
s2=get_PFC('DS02'); % given function: get_PFC.m
s=dsCombineSpecifications(s1,s2);
s=dsApplyModifications(s,{'PYa->TC','mechanism_list','+iAMPA'});
s=dsApplyModifications(s,{'TC->PYd','mechanism_list','+(iAMPA,iNMDA)''});
AND
s1=getfield(load('thalamus_awake.mat'),'specification');
s2=getfield(load('PFC_DS02.mat'),'specification');
...
OR (equivalently) --

More complicated approach using a single specification structure:

Create isfunction(): https://blogs.mathworks.com/loren/2013/08/26/what-kind-of-matlab-file-is-this/
Create dsCheckSpecification/findspecinscript(file): run(file); vars=who; for var in vars: if isfield(var,'populations'), s=var; end
in dsCheckSpecification: if .eqns == 'file.m', if isfunction('file'), s2=eval('file'); else s2=findspecinscript('file'); end; elseif .eqns == 'file.mat', s2=getfield(load('file.mat'),'spec'); end; s=dsCombineSpecifications(s,s2)
Need to support setting s.pops.eqns to a full specification. e.g., s.pops(i).eqns=get_cell('DS02PYjs',100). approach: remove pops(i) then concatenate s and pops(i).
Example: combine my PFC model with Austin's thalamic model
s.pops(1).eqns=get_thalamus('awake'); % returns full specification for the awake thalamic network
s.pops(2).eqns=get_PFC('DS02'); % returns full specification for the prefrontal network with multicompartment cells
s.cons(1).direction='PYa->TC';
s.cons(1).mechanism_list='iAMPA';
s.cons(2).direction='TC->PYd';
s.cons(2).mechanism_list={'iAMPA','iNMDA'}.
```

Documentation: Using predefined model objects from the DynaSim library:

- Predefined mechanisms are stored in *.mech files (e.g., mech1.mech, mech2.mech) and include linkers that make their functions and state variables available for use in other mechanism and population equations. They can be specified in spec.populations.equations as 'dX/dt=f(X,t); ...; {mech1,mech2,...}' or using spec.populations.mechanism_list = {'mech1','mech2',...}.
- Predefined populations of point neurons are stored in *.pop files (e.g., pop1.pop) and are standalone population models. They can be specified in spec.populations.equations (e.g., spec.populations.equations='pop1').
- Predefined networks and multicompartment neurons are stored using functions (in *.m files) (e.g., net1.m, net2.m) that return specification structures, which also specify standalone models. They can be used the same way specification structures are used; e.g., dsPlot(dsSimulate(net1)), dsPlot(dsSimulate(dsApplyModifications(net1,{'object','key',value}))), and dsPlot(dsSimulate(dsCombineSpecifications(net1,net2))).

