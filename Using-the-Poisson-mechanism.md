Poisson synaptic inputs

```
eqns='dV/dt=@current; {iNa,iK,iPoisson}; V(0)=-65; DC=2000; gext=.01';
data=dsSimulate(eqns,'time_limits',[0 1000]);
dsPlot(data,'variable',{'V','gPoisson'});
```
REFERENCE (default iPoisson parameters):

poisson parameters:
- baseline=0;     % sp/s, baseline rate
- DC=2000;        % sp/s, steady component of the signal
- AC=0;           % sp/s, oscillatory component of the signal
- f=0;            % Hz, modulation frequency of the signal
- phi=0;          % radians, phase at which the signal begins
- onset=0;        % ms, start time of signal
- offset=inf;     % ms, stop time of signal

synaptic parameters
- gext=.01;       % max synaptic conductance
- Eext=0;         % mV, synaptic reversal potential
- tau=2;          % ms, synaptic time constant

