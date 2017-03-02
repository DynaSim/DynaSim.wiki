Installing DynaSim is VERY easy! Just follow these steps:

1. Download the DynaSim toolbox using Git, so you have access to all the latest updates:
    - If using Git on the Mac/Linux command line (aka terminal), run the command

        `git clone https://github.com/dynasim/dynasim.git`

    - Alternatively, you can also use [GitHub Desktop](https://desktop.github.com/)
2. If you don't already have one, create a file named `startup.m` located in
    - If Mac/Linux, use this folder: `<home folder>/Documents/MATLAB`
    - If Windows, use this folder: `<home folder>\Documents\MATLAB`
3. Put the below in the file:
    - If Mac/Linux, add this line: `addpath(genpath('/your/custom/path/to/dynasim'))`
    - If Windows, add this line: `addpath(genpath('\your\custom\path\to\dynasim'))`
4. Make sure that your startup file DOES NOT change the current directory (i.e., no commands "cd ANYTHING"). This will cause problems during submission of batch jobs on a cluster.

That's it! This should work identically on your local computer AND the SCC cluster.