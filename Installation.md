Installing DynaSim is VERY easy! Just follow these steps:

1. Download the DynaSim toolbox using Git, so you have access to all the latest updates:
    - If using Git on the Mac/Linux command line (aka terminal), run the command

        `git clone https://github.com/dynasim/dynasim.git`

    - Alternatively, you can also use [GitHub Desktop](https://desktop.github.com/)
2. If you don't already have one, create a file named `startup.m` located in
    - If Mac/Linux, `<home folder>/Documents/MATLAB`
    - If Windows, `<home folder>\Documents\MATLAB`
3. Put the below in the file:
    - If Mac/Linux, `addpath(genpath('/your/custom/path/to/dynasim'))`
    - If Windows, `addpath(genpath('\your\custom\path\to\dynasim'))`

That's it! This should work identically on your local computer AND the SCC cluster.