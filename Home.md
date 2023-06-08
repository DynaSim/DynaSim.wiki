### Welcome to DynaSim!

DynaSim is an open-source MATLAB/GNU Octave toolbox for rapid prototyping of neural models and batch simulation management. It is designed to speed up and simplify the process of generating, sharing, and exploring network models of neurons with one or more compartments. Models can be specified by equations directly (similar to XPP or the Brian simulator) or by lists of predefined or custom model components. DynaSim supports arbitrarily complex population models and networks of interconnected populations. The toolbox also includes a large set of features that simplify exploring model dynamics over parameter spaces, running simulations in parallel using both multicore processors and high-performance computer clusters, and analyzing and plotting large numbers of simulated data sets in parallel. It includes a graphical user interface (DynaSim GUI) that supports full functionality without requiring user programming.

If you use DynaSim for your published research, please cite this introductory article:

Sherfey JS, Soplata AE, Ardid S, Roberts EA, Stanley DA, Pittman-Polletta BR and Kopell NJ (2018) [DynaSim: A MATLAB Toolbox for Neural Modeling and Simulation](https://www.frontiersin.org/articles/10.3389/fninf.2018.00010/full). *Front. Neuroinform*. 12:10. doi: 10.3389/fninf.2018.00010

See the DynaSim Toolbox in action, with [Getting started tutorial](https://github.com/DynaSim/DynaSim/wiki/DynaSim-Getting-Started-Tutorial) and the [UnbiasedCompetition](https://viewer.mathworks.com/?viewer=live_code&url=https%3A%2F%2Fwww.mathworks.com%2Fmatlabcentral%2Fmlc-downloads%2Fdownloads%2Ffe60af44-d049-4d06-ac8e-7a1bb95b32e9%2F3de73bfe-53a6-4cad-9310-9894687c4c65%2Ffiles%2Fdemos%2Fexamples%2FUnbiasedCompetitionPNAS2019_tutorial%2FUnbiasedCompetitionPNAS2019_tutorial.mlx&embed=web) demonstration live script.

### Documentation
- [Installation](https://github.com/DynaSim/DynaSim/wiki/Installation)
- Tutorials
  - [Getting started with DynaSim](https://github.com/DynaSim/DynaSim/wiki/DynaSim-Getting-Started-Tutorial)
  - [Graphical User Interface (GUI) Tutorial](https://github.com/DynaSim/DynaSim/wiki/Dynasim-Graphical-User-Interface-(GUI)-Tutorial)
  - [High performance computing](https://github.com/DynaSim/DynaSim/wiki/High-performance-computing)
  - [Multi-compartment and large network models](https://github.com/DynaSim/DynaSim/wiki/Multicompartment-and-large-network-models)
  - [Combining models](https://github.com/DynaSim/DynaSim/wiki/Combining-models)
  - [Using predefined populations](https://github.com/DynaSim/DynaSim/wiki/Using-predefined-populations)
  - [Making predefined populations](https://github.com/DynaSim/DynaSim/wiki/Making-predefined-populations)
  - [Using custom models and mechanisms](https://github.com/DynaSim/DynaSim/wiki/Using-Custom-Models-and-Mechanisms)
  - [Global sensitivity analysis for PBPK modeling](https://github.com/DynaSim/DynaSim/wiki/PBPK-Sensitivity-Analysis)
- Live Script Tutorials
  - [Striatal Unbiased Competition Model](https://viewer.mathworks.com/?viewer=live_code&url=https%3A%2F%2Fwww.mathworks.com%2Fmatlabcentral%2Fmlc-downloads%2Fdownloads%2Ffe60af44-d049-4d06-ac8e-7a1bb95b32e9%2F3de73bfe-53a6-4cad-9310-9894687c4c65%2Ffiles%2Fdemos%2Fexamples%2FUnbiasedCompetitionPNAS2019_tutorial%2FUnbiasedCompetitionPNAS2019_tutorial.mlx&embed=web) ([m-file](https://github.com/DynaSim/DynaSim/blob/master/demos/examples/UnbiasedCompetitionPNAS2019_tutorial/UnbiasedCompetitionPNAS2019_tutorial.m)) 
  - [Frontoparietal rate models of working memory and decision making](https://viewer.mathworks.com/?viewer=live_code&url=https%3A%2F%2Fwww.mathworks.com%2Fmatlabcentral%2Fmlc-downloads%2Fdownloads%2Ffe60af44-d049-4d06-ac8e-7a1bb95b32e9%2F3de73bfe-53a6-4cad-9310-9894687c4c65%2Ffiles%2Fdemos%2Fexamples%2FMeanfield_NMDA_WMDM%2Fmeanfield_NMDA_WMDM.mlx&embed=web) ([m-file](https://github.com/DynaSim/DynaSim/blob/master/demos/examples/Meanfield_NMDA_WMDM/meanfield_NMDA_WMDM.m))
  - [Network resonance in prefrontal cortex](https://viewer.mathworks.com/?viewer=live_code&url=https%3A%2F%2Fwww.mathworks.com%2Fmatlabcentral%2Fmlc-downloads%2Fdownloads%2Ffe60af44-d049-4d06-ac8e-7a1bb95b32e9%2F3de73bfe-53a6-4cad-9310-9894687c4c65%2Ffiles%2Fdemos%2Fexamples%2FNetworkResonance_tutorial%2FNetworkResonance_tutorial.mlx&embed=web) ([m-file](https://github.com/DynaSim/DynaSim/blob/master/demos/examples/NetworkResonance_tutorial/NetworkResonance_script.m))
- Examples
  - [Monitoring spikes, LIF networks, and STDP](https://github.com/DynaSim/DynaSim/wiki/Integrate-and-fire-networks)
  - [Using the iPoisson input mechanism](https://github.com/DynaSim/DynaSim/wiki/Using-the-Poisson-mechanism)
  - [Delay differential equations](https://github.com/DynaSim/DynaSim/wiki/Delay-differential-equations)
  - [Model Specification Using Equation Strings](https://github.com/DynaSim/DynaSim/wiki/Full-Model-Specification-Using-Equation-Strings)
  - [Harmonic oscillators](https://github.com/DynaSim/DynaSim/blob/master/demos/examples/dsHarmonicOscillator.m)
  - [2D Reaction-diffusion equations](https://github.com/DynaSim/DynaSim/blob/master/demos/examples/dsReactionDiffusion2D.m)
  - [2D Shunting network](https://github.com/DynaSim/DynaSim/blob/master/demos/examples/dsShuntingNetwork2D.m)
  - [Cortical network with multicompartment neurons](https://github.com/jsherfey/PFC_models) (repository)
  - [Thalamic TC/RE model (Soplata et al., 2017)](https://github.com/asoplata/propofol-coupling-2017-mechanisms) (deprecated)
  - [Thalamocortical model (Krishnan et al., 2016)](https://github.com/asoplata/dynasim-krishnan-2016-model) (deprecated)
- Reference
  - [Function Reference](https://dynasim.github.io/docs/function_reference/)
  - [Option Reference](https://github.com/DynaSim/DynaSim/wiki/Option-reference)
  - [Data Structure Reference](https://github.com/DynaSim/DynaSim/wiki/Data-Structure-Reference)
  - [Mechanism File Precedence Order](https://github.com/DynaSim/DynaSim/wiki/Mechanism-File-Precedence-Order)
- Best Practices and FAQ
  - [Best Practices](https://github.com/DynaSim/DynaSim/wiki/User-Advice-and-Best-Practices)
  - [Frequently Asked Questions](https://github.com/DynaSim/DynaSim/wiki/Frequently-Asked-Questions)

### Support
- How to get the most effective support:
  - Join the [user mailing list](https://groups.google.com/g/dynasim-users) to ask questions and discuss DynaSim.
  - Report code bugs and feature requests on the [issues page](https://github.com/DynaSim/DynaSim/issues).
- [Troubleshooting](https://github.com/DynaSim/DynaSim/wiki/Troubleshooting)
- [MATLAB support in DynaSim](https://github.com/DynaSim/DynaSim/wiki/MATLAB-support-in-DynaSim)
- [GNU Octave support in DynaSim](https://github.com/DynaSim/DynaSim/wiki/GNU-Octave-support-in-DynaSim)

### Developers
- [Developer Central](https://github.com/DynaSim/DynaSim/wiki/Developer-Central)