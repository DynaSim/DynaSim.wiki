* How to do voltage clamp mode?
  * Set the capacitance to infinity and control the clamped voltage by adjusting the initial voltage value
* How to vary inclusion of mechanisms without changing model qualitatively (e.g., for use with compilation)?
  * To prevent recompiles when using `compile_flag=1`, include all mechanisms and vary the conductance from 0
* How to change a parameter midway through a simulation?
  * The way to achieve this is to define the parameter as a function of time.
  * Example: (leak current turns on at t=50ms)
    ```matlab
    eqns='dV/dt=10+@current+gl(t)*(V+65); {iNa,iK}; gl(t)=0*(t<50)+.8*(t>50)';
    dsPlot(dsSimulate(eqns));
    ```
* How to vary a specific mechanism's parameter when the parameter name is shared by multiple mechanisms?
  * Use `{'pop.mech','param',values}` in the vary cell array
* How to change default figure size?
  * see [this](https://github.com/DynaSim/DynaSim/issues/113#issuecomment-285517400) discussion. One way is to add code like this to the startup.m file:
    ```matlab
    w = 800;
    h = 600;
    monitors = get(0,'MonitorPositions');
    x = 0.5*(monitors(1,3)-w);
    y = 0.5*(monitors(1,4)-h);
    set(0, 'DefaultFigurePosition',[x y w h]);
    ```