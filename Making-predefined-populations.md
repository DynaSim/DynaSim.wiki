## Naming convention
Predefined populations are stored in text files (e.g., ['IB.pop'](https://github.com/DynaSim/DynaSim/blob/master/models/IB.pop)) and simulated by passing the file name to dsSimulate (e.g., dsSimulate('IB')) or by equating population equations to it in the DynaSim specification structure ([see example](https://github.com/DynaSim/DynaSim/wiki/Using-predefined-populations)).

## What to include
A population file describes a system/model, e.g. of a particular type of neuron. This is essentially a file that stores a predefined specification structure.

```matlab
% populationName:
pop1:

% ODEs
dV/dt=(Iapp+@current)./Cm;

% Parameters
%  Mixed between semicolon separated lists and separate lines
Iapp=0; gNaF=100; gKDR=5; gM=1.5; Cm=1


```