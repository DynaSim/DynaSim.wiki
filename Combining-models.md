DynaSim makes it easy to combine two or more existing DynaSim models. For instance, if you created a cortical model and someone else created a thalamic model, it is easy to combine them into a larger, thalamocortical model by concatenating their specifications and adding connections between their populations or compartments. This example demonstrates how that can be achieved in DynaSim. The procedure is the same whether cells have one or more compartments and whether networks have one or more populations. This page demonstrates using the `dsCombineSpecifications` function to concatenate the specifications and adding connections between them either manually or using the `dsApplyModifications` function.

Contents:
- [Method 1: manually add connections](#manually-add-connections)
- [Method 2: use `dsApplyModifications` to add connections](#useing-dsapplymodifications-to-add-connections)
- [Specifying connectivity matrices](#specifying-connectivity-matrices)
- [Advanced tips](#advanced-tips)

## Manually add connections

## Using `dsApplyModifications` to add connections

## Specifying connectivity matrices

## Advanced tips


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
