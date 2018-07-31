## Naming convention
Predefined populations are stored in text files (e.g., ['IB.pop'](https://github.com/DynaSim/DynaSim/blob/master/models/IB.pop)) and simulated by passing the file name to dsSimulate (e.g., dsSimulate('IB')) or by equating population equations to it in the DynaSim specification structure ([see example](https://github.com/DynaSim/DynaSim/wiki/Using-predefined-populations)).

## What to include
A population file describes a system/model, e.g. of a particular type of neuron. This file essentially stores a predefined specification. The syntax is identical to using the equation notation with a cell array of strings, except for the addition of the `populationName:` line at the top, and the strings being written without the apostrophe: `'`.

```matlab
% populationName:
pop1:

% ODEs
dV1/dt=(Iapp+@current)./Cm;
dV2/dt=(@current+E-V+R.*Iapp+@current)./tau; V(0)=reset

% ICs
V1(0)=-70
V2(0)=reset

% Parameters
%  Mixed between semicolon separated lists and separate lines
Iapp=0; gNaF=100; gKDR=5; gM=1.5; Cm=1
reset=-75; thresh=-55; tau=10; R=10; E=-70
```

***

_Inspired by feedback from Matt Ning_