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
  * see [issue #62](https://github.com/DynaSim/DynaSim/issues/62)
* How to vary a specific mechanism's parameter when the parameter name is shared by multiple mechanisms?
  * Use `{'popX.mechY','param',values}` in the vary cell array
* How to change default figure size?
  * see [issue #113](https://github.com/DynaSim/DynaSim/issues/113) discussion. One way is to add code like this to the startup.m file:
    ```matlab
    w = 800;
    h = 600;
    monitors = get(0,'MonitorPositions');
    x = 0.5*(monitors(1,3)-w);
    y = 0.5*(monitors(1,4)-h);
    set(0, 'DefaultFigurePosition',[x y w h]);
    ```
* How to get data from the calculation functions called by the plot functions (e.g. peak frequency from peak power)?
  * All calc functions used in the plot function can be independently called to get results stored in the desired fields
  * Analysis results should be obtained using the calc functions (i.e., not the plot functions)
  * If the calc function is called first and the fields are present in data, then dsPlot() uses the values in the field without re-analyzing the data.
  * see [issue #56](https://github.com/DynaSim/DynaSim/issues/56)