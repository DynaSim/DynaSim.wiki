Compartments can be specified using the "populations" field or the
"compartments" field; the latter is an alias for the former; it was
added for conceptual clarity in the model specification.

Excitatory cell S driving two-comparmtent E-cell:
```
s=[];
s.populations(1).name='S';
s.populations(1).equations='dv/dt=@current+10;{iNa,iK}';
s.compartments(1).name='Edend';
s.compartments(1).equations='dv/dt=@current;{iNa,iK}';
s.compartments(2).name='Esoma';
s.compartments(2).equations='dv/dt=@current;{iNa,iK}';
s.connections(1).direction='S->Edend';
s.connections(1).mechanism_list='iAMPA';
s.connections(2).direction='Edend->Esoma';
s.connections(2).mechanism_list='iCOM';

d=dsSimulate(s);
dsPlot(d);
```

For more examples that include compartmental dimensions/geometry, see
https://github.com/DynaSim/DynaSim/blob/master/demos/examples/Multicompartment_PFC_neurons/Multicompartment_PFC_neurons.m

and

https://github.com/jsherfey/PFC_models/blob/master/PFC_cells.m

TODO: Add example with morpho data in NEURON-compatible format.
