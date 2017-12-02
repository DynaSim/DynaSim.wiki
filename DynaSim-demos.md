---
- [Lorenz equations with phase plot](#lorenz)
- [Izhikevich neuron with noisy drive](#izhikevich)
---

Download DynaSim toolbox from https://github.com/dynasim/dynasim. 
  or, download using git: `git clone https://github.com/dynasim/dynasim.git`

Sign up for user mailing list at: https://groups.google.com/forum/#!forum/dynasim-users.

Tip: In Matlab, you can obtain more information associated with any function "FUNCTION_NAME"
by entering "help FUNCTION_NAME" in the command window. Use the "See also" list
at the end of the help section to browse through related help documentation.

Add DynaSim to path if it's not already there:
```
if exist('setupDynaSimPath','file')
    setupDynaSimPath;
else
    error('Add the DynaSim folder to the MATLAB path - e.g.) addpath(genpath(''/path/to/dynasim''))');
end
```

Set where to save outputs
```output_directory = dsGetConfig('demos_path');```

move to root directory where outputs will be saved
```
mkdir(output_directory);
cd(output_directory);
```

Here we go!

# DEFINING AND SIMULATING MODELS
## lorenz
Lorenz equations with phase plot

DynaSim makes it easy to simulate arbitrary systems of ordinary
differential equations. Simply write out the system in a cell array of
strings, separating equations into different strings or the same string
separated by semicolons.

```
eqns={
  's=10; r=27; b=2.666'
  'dx/dt=s*(y-x);   x(0)=1'
  'dy/dt=r*x-y-x*z; y(0)=2'
  'dz/dt=-b*z+x*y;  z(0)=.5'
};
data=dsSimulate(eqns, 'time_limits',[0 100], 'solver','rk4');
```
options:
`time_limits`: time limits on integration [ms]. 
`solver`: numerical method to use (default: rk4 = "4th-order Runge-Kutta").

All models are numerically integrated using a DynaSim solver function
created uniquely for a given model and stored in a directory named
"solve". The file that solves the system (i.e,. numerically integrates
it) is stored in data.simulator_options and can be viewed or rerun afterwards:
```edit(data.simulator_options.solve_file)```
Every component of the model is assigned to a "population", and the
population name (default: 'pop1') is prepended to all variable and
function names.

Simulated data can be easily plotted using the resulting data structure:
```
figure; plot(data.pop1_x,data.pop1_z); % <-- Figure 1 in DynaSim paper
title('Lorenz equations'); xlabel('x'); ylabel('z')
```

![lorenz](https://github.com/DynaSim/docs/blob/master/lorenz.png)

## izhikevich

Izhikevich neuron with noisy drive

Reference: p274 of "Dynamical Systems in Neuroscience" by Izhikevich.

The DynaSim data structure always contains the model state variables,
time vector, and a copy of the DynaSim model structure that was
simulated. Additionally, functions can be recorded and returned in the
DynaSim data structure if indicated using the "monitor" keyword.
Syntax: monitor FUNCTION

```
eqns={
  'C=100; vr=-60; vt=-40; k=.7; Iapp=70; ton=200; toff=800'
  'a=.03; b=-2; c=-50; d=100; vpeak=35'
  'dv/dt=(k*(v-vr)*(v-vt)-u+I(t))/C; v(0)=vr'
  'du/dt=a*(b*(v-vr)-u); u(0)=0'
  'if(v>vpeak)(v=c; u=u+d)'
  'I(t)=Iapp*(t>ton&t<toff).*(1+.5*rand(1,Npop))' % define applied input using reserved variables 't' for time and 'dt' for fixed time step of numerical integration
  'monitor I'                            % indicate to store applied input during simulation
  'monitor w(t)=u.*v'                    % defining a function of state variables to monitor (note that monitor expressions follow Matlab's syntax)
};
data=dsSimulate(eqns, 'time_limits',[0 1000]);

% plot the simulated voltage and monitored input function
figure; % <-- Figure 2 in DynaSim paper
subplot(2,1,1); plot(data.time,data.pop1_v); % plot voltage
xlabel('time (ms)'); ylabel('v'); title('Izhikevich neuron')
subplot(2,1,2); plot(data.time,data.pop1_I); % plot input function
xlabel('time (ms)'); ylabel('Iapp');
```

![izhikevich](https://github.com/DynaSim/docs/blob/master/izhikevich.png)

Note: "t", "dt", and "T" are special variables that can be used in model
equations. "t" represents the current time point of the simulation.
"dt" is the fixed time step used for numeric integration. "T" is the full
simulated time vector defined before simulation begins.

![IB](https://github.com/DynaSim/docs/blob/master/IB.png)

![ping-architecture](https://github.com/DynaSim/docs/blob/master/ping-architecture.png)

![ping-dynamics](https://github.com/DynaSim/docs/blob/master/ping-dynamics.png)

![ping-vary](https://github.com/DynaSim/docs/blob/master/ping-vary.png)

![ping-gui](https://github.com/DynaSim/docs/blob/master/ping-gui.png)

![dynasim-structures](https://github.com/DynaSim/docs/blob/master/dynasim-structures.png)

![specification-and-model-structures](https://github.com/DynaSim/docs/blob/master/specification-and-model-structures.png)

![single-simulation-workflow](https://github.com/DynaSim/docs/blob/master/single-simulation-workflow.png)
