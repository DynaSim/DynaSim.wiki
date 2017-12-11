Networks of [integrate-and-fire neurons](https://en.wikipedia.org/wiki/Biological_neuron_model#Integrate-and-fire) with axonal delays and refractory period
- tau [ms]: membrane time constant (RC)
- tref [ms]: absolute refractory period
- delay [ms]: axonal delay
- tspike: reserved variable for storing past spike times when monitoring spikes

1 E-cell (excitatory, e.g., [pyramidal cell](https://en.wikipedia.org/wiki/Pyramidal_cell)) driving 1 I-cell (inhibitory, e.g., [interneuron](https://en.wikipedia.org/wiki/Interneuron)):
```matlab
LIF={
    'dV/dt=(E-V+R*I+noise*randn-@isyn)/tau; V(0)=-65'
    'if( any(t<tspike + tref, 1) )(V=reset)'
    'tau=10; tref=10; E=-70; thresh=-55; reset=-75; R=9; I=1.55; noise=100'
    'monitor V.spikes(thresh)'
     };

iampa={
  'gSYN=.5; ESYN=0; tauD=2; tauR=0.4; delay=15'
  'f(x) = (exp(-x/tauD)-exp(-x/tauR)).*(x>0)'
  'Isyn(V) = gSYN.*sum(f(t-tspike_pre-delay)).*(V-ESYN)'
  '@isyn += Isyn(V_post)'
};

s=[];
s.populations(1).name='E';
s.populations(1).equations=LIF;
s.populations(2).name='I';
s.populations(2).equations=LIF;
s.populations(2).parameters={'I',0,'noise',0};
s.connections(1).direction='E->I';
s.connections(1).mechanism_list='iampa';
s.mechanisms(1).name='iampa';
s.mechanisms(1).equations=iampa;

data=dsSimulate(s,'time_limits',[0 200], 'solver','rk1', 'dt',.01);
dsPlot(data);
```

For more examples, including STDP, see: https://github.com/DynaSim/DynaSim/blob/master/demos/examples/dsLIFnetwork.m
