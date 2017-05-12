Installing DynaSim is VERY easy! Just follow these steps:

1. Download the DynaSim toolbox using Git, so you have access to all the latest updates:
    - If using Git on the Mac/Linux command line (aka Terminal), run the command
        `git clone --recursive https://github.com/dynasim/dynasim.git`
        - (fyi the `--recursive` option clones git submodules)
    - Alternatively, you can also use [GitHub Desktop](https://desktop.github.com/)
2. If you don't already have one, create a file named `startup.m` in the following folder:
    - If using Mac/Linux, use this folder: `<home folder>/Documents/MATLAB`
    - If using Windows, use this folder: `<home folder>\Documents\MATLAB`
3. Put the following line in your `startup.m` file:
    - Add this line: `addpath(genpath(fullfile('your', 'custom', 'path', 'to', 'dynasim')))` if your path to Dynasim is `your/custom/path/to/dynasim`.
4. IMPORTANT: Make sure that your startup file DOES NOT change the current directory (i.e., no uses of `cd` to change directory). This prevents problems during submission of batch jobs on a cluster.

That's it! This should work identically on your local computer AND the SCC cluster.

For updates using git, run the command: `git pull --recurse-submodules`.
  - (fyi the `--recurse-submodules` option updates git submodules to the proper version)

If you want to install your own models/mechanisms, you can put them inside the `models/personal` DynaSim folder or any subfolder to your heart's content. You could even add them as submodules inside the `models/personal` folder!