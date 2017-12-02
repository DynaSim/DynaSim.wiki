---
- [Lorenz equations with phase plot](#lorenz)
---

Download DynaSim toolbox from https://github.com/dynasim/dynasim. 
  or, download using git: `git clone https://github.com/dynasim/dynasim.git`

Sign up for user mailing list at: https://groups.google.com/forum/#!forum/dynasim-users.

Tip: In Matlab, you can obtain more information associated with any function "FUNCTION_NAME"
by entering "help FUNCTION_NAME" in the command window. Use the "See also" list
at the end of the help section to browse through related help documentation.

Add DynaSim to path if it's not already there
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

time_limits: time limits on integration [ms]
solver: numerical method to use (default: rk4 = "4th-order Runge-Kutta")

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

Next demo...
## izhikevich

```
code goes here...
```

![izhikevich](https://github.com/DynaSim/docs/blob/master/izhikevich.png)

![IB](https://github.com/DynaSim/docs/blob/master/IB.png)

![ping-architecture](https://github.com/DynaSim/docs/blob/master/ping-architecture.png)

![ping-dynamics](https://github.com/DynaSim/docs/blob/master/ping-dynamics.png)

![ping-vary](https://github.com/DynaSim/docs/blob/master/ping-vary.png)

![ping-gui](https://github.com/DynaSim/docs/blob/master/ping-gui.png)

![dynasim-structures](https://github.com/DynaSim/docs/blob/master/dynasim-structures.png)

![specification-and-model-structures](https://github.com/DynaSim/docs/blob/master/specification-and-model-structures.png)

![single-simulation-workflow](https://github.com/DynaSim/docs/blob/master/single-simulation-workflow.png)
