DynaSim supports only the [latest GNU Octave version](https://octave.org/doc/latest). Following the recommendation of GNU Octave developers, users of previous versions of GNU Octave are always encouraged to install the latest stable version, which is freely available.

- Limitations of DynaSim in GNU Octave:

  - GUI: It is now compatible in the Dev branch, give it a try!
  - Use of MATLAB Coder: Not implemented in GNU Octave (the use of the Octave Coder is in progress).
  - Use of built-in solvers other than ode23 and ode45: Not implemented in GNU Octave (it's currently in the agenda).
  - Use of parallelization: `parfor` keyword exists in GNU Octave but defaults to a regular `for` loop. DynaSim acknowledges GNU Octave limitation with an informative message the first time the `parfor` function is called. We prefer that option against defaulting to an error/warning message because that was the option preferred by GNU Octave developers and because it ensures a more efficient transition whenever parfor is properly implemented in GNU Octave.