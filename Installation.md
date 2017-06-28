Installing DynaSim is VERY easy! Just follow these steps:

1. Download the DynaSim toolbox using either:
    - 1. [Zip download](https://github.com/DynaSim/DynaSim/archive/master.zip)
    - 2. [Git clone](https://github.com/DynaSim/DynaSim.git) (so you have access to all the latest updates)
      - If using Git on the Mac/Linux command line (aka Terminal), run the command
        `git clone https://github.com/dynasim/dynasim.git`
      - For updates using git, run the command `git pull` from inside the DynaSim directory.
      - Alternatively, you can also use [GitHub Desktop](https://desktop.github.com/)
2. If you don't already have one, create a file named `startup.m` in the following folder:
    - If using Mac/Linux, use this folder: `<home folder>/Documents/MATLAB`
    - If using Windows, use this folder: `<home folder>\Documents\MATLAB`
    - Put the following line in your `startup.m` file:
      - Add this line: `addpath(genpath(fullfile('your', 'custom', 'path', 'to', 'DynaSim')))` if your path to DynaSim is `your/custom/path/to/dynasim`.
    - IMPORTANT: Make sure that your startup file DOES NOT change the current directory (i.e., no uses of `cd` to change directory). This prevents problems during submission of batch jobs on a cluster.

That's it! This should work identically on your local computer AND the SCC cluster.

If you want to install your own models/mechanisms, you can put them inside the `models/personal` folder inside the main DynaSim folder, or inside any folder on the MATLAB path.